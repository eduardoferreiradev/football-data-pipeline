# Brasileirão 2026 — pipeline de dados

Acompanha resultados e alterações da Série A com Python, PostgreSQL e dbt.
Base: main de eduardoferreiradev/football-data-pipeline, commit 0b6e21e.

Primeira execução completa verificada: [evidências](docs/first_execution.md).

## Objetivo

Transformar partidas da football-data.org em uma base analítica para acompanhar
o Brasileirão 2026, preservando o que foi recebido em cada coleta. O projeto
permite analisar a campanha dos clubes e identificar alterações de resultados,
status e calendário ao longo das atualizações.

Entre as perguntas que a base ajuda a responder estão:

- Quantos pontos, vitórias e gols cada clube acumulou?
- Como o desempenho muda entre jogos em casa e fora?
- Como os clubes evoluem até determinada rodada?
- Quais partidas tiveram informações alteradas entre duas coletas?

O foco é a engenharia de dados: coleta, histórico, transformação, testes e
publicação consistente de tabelas para consultas SQL e futuras visualizações.
A classificação é calculada pelo projeto e tem
[limitações explícitas](docs/round_analysis.md); não representa uma tabela oficial.

## Arquitetura

```mermaid
flowchart TD
    API[football-data.org] --> Python[Coleta e validação em Python]
    Scheduler[Agendador diário] --> Python
    Python --> Raw[PostgreSQL: dados brutos e observações]
    Raw --> Staging[dbt: staging — normalização do JSON]
    Staging --> Intermediate[dbt: intermediate — contribuições por clube e jogo]
    Intermediate --> Marts[dbt: marts — indicadores em uma geração isolada]
    Marts --> Tests[Testes dbt]
    Tests --> Publish[Publicação em uma transação]
    Publish --> Views[Views públicas mart.*]
    Views --> SQL[Consultas e análises]
```

O diagrama resume o fluxo principal. Os modelos de comparação entre coletas
também usam as observações preservadas e os registros de ingestão.

| Parte | Responsabilidade | Onde encontrar |
| --- | --- | --- |
| Coordenação | Executar as etapas e registrar o diagnóstico de cada execução. | [src/run_pipeline.py](src/run_pipeline.py) |
| Coleta e validação | Consultar a API e rejeitar dados fora do contrato esperado. | [src/extract_matches.py](src/extract_matches.py) e [src/validation.py](src/validation.py) |
| Persistência | Manter a versão atual das partidas e as observações de cada coleta. | [src/history.py](src/history.py) e [sql/](sql/) |
| Transformação | Normalizar os dados e calcular indicadores por clube, mando e rodada. | [dbt_futebol/models/](dbt_futebol/models/) |
| Publicação | Disponibilizar a geração aprovada pelos testes por meio de views estáveis. | [src/publish.py](src/publish.py) |
| Operação | Executar os serviços locais e agendar as coletas. | [docker-compose.yml](docker-compose.yml) e [src/scheduler.py](src/scheduler.py) |

Cada partida elegível gera duas contribuições na camada intermediária: uma para
o mandante e outra para o visitante. Somar essas contribuições permite calcular
pontos, vitórias, empates, derrotas e gols sem duplicar a lógica em cada análise.
Se a construção ou os testes falharem, a publicação anterior continua disponível.

## Exemplo de resultado

O modo `--sample`, descrito em [Executar](#executar), permite explorar o fluxo
sem token da API. Ele usa [quatro partidas sintéticas de 2025](data/sample/football_data_bsa_matches_sample.json),
separadas dos dados reais pela origem `sample`.

Após a execução completa desse modo, consulte o desempenho dos clubes no PostgreSQL:

```sql
SELECT
    team_name AS clube,
    matches_played AS jogos,
    wins AS vitorias,
    draws AS empates,
    losses AS derrotas,
    points AS pontos,
    goal_difference AS saldo
FROM mart.team_performance
WHERE source = 'sample'
  AND competition_code = 'BSA'
  AND season_year = 2025
ORDER BY points DESC, goal_difference DESC, goals_for DESC, team_name;
```

Resultado esperado para o arquivo de exemplo incluído no repositório:

| clube | jogos | vitorias | empates | derrotas | pontos | saldo |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Atletico Mineiro | 1 | 1 | 0 | 0 | 3 | 3 |
| Santos | 1 | 1 | 0 | 0 | 3 | 2 |
| Flamengo | 1 | 1 | 0 | 0 | 3 | 1 |
| Corinthians | 1 | 0 | 1 | 0 | 1 | 0 |
| Sao Paulo | 1 | 0 | 1 | 0 | 1 | 0 |
| Palmeiras | 1 | 0 | 0 | 1 | 0 | -1 |
| Fluminense | 1 | 0 | 0 | 1 | 0 | -2 |
| Gremio | 1 | 0 | 0 | 1 | 0 | -3 |

A tabela demonstra o modelo [team_performance](dbt_futebol/models/marts/team_performance.sql),
sem representar resultados reais ou uma classificação oficial. Outras consultas
estão em [queries/example_queries.sql](queries/example_queries.sql) e
[queries/round_analysis.sql](queries/round_analysis.sql).

## Executar

Requisitos: Docker Desktop iniciado. Copie .env.example para .env e configure
FOOTBALL_DATA_API_TOKEN. Porta local padrão 5434; rede e volume pertencem
exclusivamente ao projeto brasileirao-2026.

    docker compose run --build --rm pipeline

Sobe PostgreSQL, coleta BSA 2026, valida 380 jogos, 20 clubes e 38 rodadas,
prepara o schema, preserva observações, atualiza raw e executa dbt build.
Falhas retornam código diferente de zero.

data/runs/<execution_id>/response.json e report.json guardam a resposta e o
diagnóstico por etapa. Esses arquivos são locais e ignorados pelo Git.

    docker compose run --rm pipeline --sample
    docker compose run --rm pipeline --input data/runs/EXECUTION_ID/response.json

O sample é sintético, de 2025, separado por source=sample.

## Consistência e limites desta primeira entrega

- raw.matches guarda a versão mais recente por (source, match_id).
- raw.observations guarda cada observação e ops.runs registra a ingestão.
- Repetir um lote cria outra observação, sem duplicar partidas atuais.
- Partidas e sucesso da ingestão são transacionais. report.json distingue
  ingestão de sucesso completo, que também depende do dbt.
- Lote vazio, duplicatas, escopo errado e placares inválidos são rejeitados.
- Calendário incompleto bloqueia a execução; partidas ausentes não são apagadas.
- O histórico começa na primeira coleta preservada.
- dbt constrói uma geração isolada; somente depois dos testes o publicador troca
  as views dos marts em uma transação. Falhas preservam a publicação anterior.
- Migrações versionadas registram checksums e preservam o banco já existente.
- Consulte [publicação, migrações e rollback](docs/publication.md). A implementação
  foi validada em testes e aplicada ao banco local em 03/11/2026.

## Mudanças entre coletas

O relatório de cada nova execução inclui o resumo de alterações. Consulte
[as regras](docs/collection_changes.md) e [os exemplos SQL](queries/collection_changes.sql)
para ver campos anteriores e novos e distinguir baseline, partidas novas e ausentes.

## Classificação e rodadas

Os modelos incluem desempenho acumulado, classificação calculada e cobertura por
rodada. Consulte [regras e limitações](docs/round_analysis.md) e
[consultas prontas](queries/round_analysis.sql).

## Execução diária

O serviço scheduler executa diariamente às 6h de Brasília, com estado persistente
e tentativas limitadas. Consulte [ativação, diagnóstico e limites](docs/scheduling.md).

    docker compose --profile scheduled up -d --build scheduler

O computador e o Docker precisam estar ativos. Ao retornar, o serviço recupera o
ciclo pendente mais recente.

## Desenvolvimento

    python -m venv .venv
    .venv/Scripts/python.exe -m pip install -r requirements.txt -r requirements-dev.txt
    .venv/Scripts/python.exe -m pytest
    .venv/Scripts/ruff.exe check src tests
