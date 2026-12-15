# ADR-013: Adotar Laravel Scout com Meilisearch para busca de pacientes

- **Status:** Rejected
- **Date:** 2023-06-06

## Contexto

Em maio de 2023, clínicas maiores passaram a reclamar que a busca de pacientes por nome no painel não encontrava resultados quando a recepção digitava nomes com erros ortográficos ou sem acentos (por exemplo, "Joao Sauza" em vez de "João Souza"). Em 2023-05-09, Marcos Teixeira e Thiago Fonseca propuseram testar **Laravel Scout com Meilisearch** como motor de busca tolerante a erros de digitação. Rafael Lima aprovou o experimento como uma POC com prazo de duas semanas para avaliação com números reais.

A POC entrou em operação entre 2023-05-16 e 2023-05-18. Durante o período de teste, em 2023-05-24, o contêiner do Meilisearch reiniciou de madrugada, fazendo com que atualizações daquela janela se perdessem e deixando o índice da clínica Serra Azul desatualizado (pacientes recém-cadastrados não apareciam na busca), exigindo reindexação manual.

## Opções Consideradas

- **Opção 1 — Adotar Laravel Scout + Meilisearch em contêiner dedicado:** oferece busca tolerante a erros de digitação e acentos, mas adiciona um serviço stateful externo ao banco principal exigindo sincronização de índice, reindexação após falhas, backup e monitoramento/alertas.
- **Opção 2 — Manter a busca diretamente no PostgreSQL (revertendo a POC):** sem novos componentes operacionais para manter; para o volume atual (a maior clínica possuía cerca de 30 mil pacientes), o banco relacional atende adequadamente, podendo evoluir com melhorias no filtro por nome no próprio PostgreSQL se necessário.

## Decisão

**Rejeitar** a adoção de Laravel Scout com Meilisearch em produção e **reverter integralmente** os commits da POC na branch `main` em 2023-06-06, desligando o contêiner do Meilisearch e mantendo a busca de pacientes diretamente no PostgreSQL.

## Consequências

### Positivas
- Evitou adicionar um serviço stateful extra (Meilisearch) à topologia de produção e toda a sobrecarga operacional associada (manutenção de índices, reindexação após reinícios, backups e alertas).
- Eliminou o risco de inconsistência entre o cadastro de pacientes no PostgreSQL e o índice de busca (problema já observado na Serra Azul durante a POC).
- Validou a decisão de forma empírica em duas semanas antes de consolidar a dependência.

### Negativas
- A busca de pacientes por nome no painel permaneceu baseada em consulta simples no PostgreSQL (`ILIKE`), sem tolerância nativa a erros de digitação ou divergências de acentuação.

## Evidências

### Commits
- `a08461f` (`2023-05-16`): `feat: busca de pacientes com scout (poc)` — adiciona o pacote Laravel Scout ao `composer.json`, cria `config/scout.php` e aplica `Searchable` em `app/Models/Paciente.php`.
- `0494bd3` (`2023-05-16`): `chore: meilisearch no compose` — adiciona contêiner do Meilisearch ao `docker-compose.yml`.
- `8629f57` (`2023-05-18`): `feat: indexa pacientes no meilisearch` — altera `app/Http/Controllers/PacienteController.php` para consultar via Scout.
- `a9de541` (`2023-06-06`): `Revert "feat: indexa pacientes no meilisearch"` — reverte uso do Scout no `app/Http/Controllers/PacienteController.php`.
- `307e564` (`2023-06-06`): `Revert "chore: meilisearch no compose"` — remove Meilisearch do `docker-compose.yml`.
- `c99efbb` (`2023-06-06`): `Revert "feat: busca de pacientes com scout (poc)"` — remove a dependência do Scout e `config/scout.php`.

### Arquivos do repositório
- `config/scout.php` — criado na POC (`a08461f`) e removido no revert (`c99efbb`).
- `app/Http/Controllers/PacienteController.php` — busca de pacientes revertida para consulta no PostgreSQL (`a9de541`).
- `app/Models/Paciente.php` — trait `Searchable` adicionada em `a08461f` e removida em `c99efbb`.
- `docker-compose.yml` — serviço Meilisearch adicionado em `0494bd3` e removido em `307e564`.

### Rastros
- `contexto/slack/geral.md` (`2023-05-09`, `2023-05-18`, `2023-05-24`, `2023-06-06`, Marcos Teixeira, Thiago Fonseca, Juliana Prado, Helena Duarte, Rafael Lima) — documenta a motivação da POC, o incidente de desatualização do índice na Serra Azul após restart e a decisão consensual de reverter por não compensar para o volume de ~30 mil pacientes.
