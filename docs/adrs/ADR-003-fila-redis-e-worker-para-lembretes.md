# ADR-003: Processar lembretes de forma assíncrona com fila Redis e worker dedicado

- **Status:** Accepted
- **Date:** 2020-02-12

## Contexto

No MVP de 2019 (`2187466`), o envio de lembretes era executado de forma síncrona pelo comando `php artisan lembretes:enviar`, agendado no cron a cada 10 minutos. Em fevereiro de 2020, com o crescimento do número de clínicas e a lentidão do servidor SMTP da VPS no período da tarde, uma execução do comando chegou a durar 14 minutos. Como o cron disparava uma nova execução a cada 10 minutos, duas execuções se sobrepunham, selecionavam os mesmos agendamentos e enviavam lembretes duplicados (duas ou três vezes) aos pacientes.

Aplicar apenas `withoutOverlapping()` no agendador foi avaliado como paliativo insuficiente: evitaria a sobreposição, mas faria execuções seguintes serem puladas, atrasando o envio dos lembretes.

## Opções Consideradas

- **Opção 1 — Fila Redis com worker dedicado em contêiner separado:** sobe Redis para gerenciar a fila (`QUEUE_CONNECTION=redis`), separa o agendamento em um comando leve (`lembretes:enfileirar` com `withoutOverlapping()` e trava de cache por agendamento) e processa cada envio no job `EnviarLembreteAgendamento` em fila dedicada `notificacoes`.
- **Opção 2 — Driver `database` do Laravel (tabela `jobs` no PostgreSQL):** descartada por Rafael Lima porque o polling constante e os locks do worker sobrecarregariam o PostgreSQL, que já operava no limite na VPS à tarde, além da indefinição de em qual schema a tabela `jobs` deveria residir no modelo multi-schema então vigente.
- **Opção 3 — Amazon SQS:** descartada porque a Horalis ainda rodava em VPS única e a equipe não quis abrir conta na AWS apenas para o serviço de filas.

## Decisão

Substituir o envio síncrono de lembretes por **processamento assíncrono usando Redis como broker de filas e um contêiner de worker dedicado**:
- renomear e simplificar o comando agendado para `lembretes:enfileirar` (com `withoutOverlapping()` e trava de deduplicação em cache por agendamento — originalmente `lembretes:enfileirado:{$tenant->id}:{$id}` em `8142e75`, simplificada para `lembretes:enfileirado:{$id}` após a unificação do banco em `827b1b7`);
- encapsular o envio individual no job `EnviarLembreteAgendamento`, despachado na fila dedicada `notificacoes` (separada da fila `default`);
- manter a tabela `failed_jobs` no banco para registro e reprocessamento de falhas.

## Consequências

### Positivas
- O tempo de execução do comando agendado caiu de 14 minutos para cerca de 3 segundos em produção, eliminando as reclamações de lembretes duplicados.
- Desacoplou a latência de provedores externos de notificação da execução do agendador e permitiu reprocessamento (`queue:retry`) em incidentes (comprovado no postmortem de 2022-04-12).
- Introduziu o Redis na topologia do sistema, posteriormente reaproveitado para cache e sessões HTTP ([ADR-009](ADR-009-sessoes-http-no-redis.md)).

### Negativas
- Adicionou dois novos componentes operacionais para gerenciar e monitorar (instância Redis e processo de worker).
- Exigiu cuidado operacional posterior com coordenação de timeouts e retentativas entre job, worker e `retry_after` do Redis (evidenciado em 2024-03-12 quando instabilidade no Twilio causou jobs presos e repetidos).

## Evidências

### Commits
- `2187466` (`2019-06-04`): `lembrete de consulta por email` — implementação síncrona original (`app/Console/Commands/EnviarLembretes.php`) substituída por esta decisão.
- `e4cf1d5` (`2020-02-12`): `redis e worker no docker-compose` — adiciona serviços `redis` e `worker` ao ambiente e configuração de supervisor.
- `2fb26b9` (`2020-02-13`): `job de envio do lembrete` — cria `app/Jobs/EnviarLembreteAgendamento.php` e configura fila Redis.
- `d79772d` (`2020-02-17`): `lembretes:enviar vira lembretes:enfileirar` — substitui `app/Console/Commands/EnviarLembretes.php` por `app/Console/Commands/EnfileirarLembretes.php`.
- `6252025` (`2020-02-19`): `tabela de failed jobs` — habilita persistência de jobs falhos.
- `8142e75` (`2020-02-27`): `evita lembrete duplicado na fila` — adiciona trava de idempotência em cache por agendamento.

### Arquivos do repositório
- `app/Console/Commands/EnfileirarLembretes.php` — comando leve que enfileira jobs com lock de cache.
- `app/Console/Commands/EnviarLembretes.php` — comando síncrono original (removido em `d79772d`).
- `app/Jobs/EnviarLembreteAgendamento.php` — job assíncrono na fila `notificacoes`.
- `app/Console/Kernel.php` — agenda `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()`.
- `config/queue.php` — define conexão `redis` como padrão.
- `docker-compose.yml` — define os containers `redis` e `worker`.

### Rastros
- `contexto/slack/arquitetura.md` (`2020-02-11` a `2020-02-18`, Marcos Teixeira, Juliana Prado, Rafael Lima) — relata o incidente de 14 minutos, avalia `withoutOverlapping`, `database`, `SQS` e `Redis`, e registra a queda do comando para 3 segundos.
- `docs/postmortems/2022-04-12-deploy-travado.md` (`2022-04-14`) — confirma a fila `notificacoes` no Redis e o reprocessamento via `queue:retry`.
