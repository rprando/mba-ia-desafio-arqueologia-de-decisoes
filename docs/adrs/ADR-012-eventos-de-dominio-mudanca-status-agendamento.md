# ADR-012: Desacoplar efeitos colaterais de agendamento com eventos de domínio e listeners

- **Status:** Accepted
- **Date:** 2022-10-04

## Contexto

Em outubro de 2022, a transição de status de um agendamento — antes manipulada diretamente nos controllers do painel e da API — foi centralizada no método `Agendamento::alterarStatus()`, que passou a disparar o evento de domínio `App\Events\AgendamentoStatusAlterado`. Dois dias depois (`2022-10-06`), o primeiro listener (`RegistrarMudancaDeStatus`) foi registrado em `EventServiceProvider` para gravar em log as mudanças de status; em novembro de 2023 (`2023-11-14`), um segundo listener (`AvisarListaEspera`) foi acoplado ao mesmo evento para reagir a cancelamentos.

- **Needs Input:** Nenhum arquivo em `contexto/` ou `docs/` menciona a criação do evento `AgendamentoStatusAlterado` nem os motivos que levaram Marcos Teixeira a introduzir arquitetura orientada a eventos internos em outubro de 2022 (por exemplo, se havia requisito explícito de auditoria de status ou previsão prévia de novos consumidores como a lista de espera).

## Opções Consideradas

- **Opção 1 — Eventos de domínio síncronos in-process do Laravel (`EventServiceProvider` + `AgendamentoStatusAlterado` + listeners dedicados):** centraliza a emissão no model `Agendamento` e permite anexar múltiplos efeitos colaterais independentes sem modificar os controllers do painel ou da API.
- **Needs Input:** As fontes não registram quais alternativas foram consideradas (por exemplo, chamadas diretas em um serviço de agendamento, Eloquent Model Observers ou listeners assíncronos enfileirados via `ShouldQueue` no Redis).

## Decisão

Centralizar mudanças de status de agendamentos em `Agendamento::alterarStatus()` disparando o evento `App\Events\AgendamentoStatusAlterado`, com registro explícito dos listeners síncronos no array `$listen` de `App\Providers\EventServiceProvider` (`RegistrarMudancaDeStatus` e, posteriormente, `AvisarListaEspera`).

## Consequências

### Positivas
- Desacoplou os fluxos de escrita do painel (`AgendamentoController::updateStatus`) e da API (`Api\V1\AgendamentoController::store` e `destroy`) dos efeitos colaterais de auditoria e lista de espera.
- Permitiu adicionar a reação de cancelamento para a lista de espera em 2023 (`3f24942`) apenas criando um novo listener e registrando-o em `$listen` no `EventServiceProvider`, sem alterar os controllers existentes.

### Negativas
- Como nenhum listener implementa `ShouldQueue`, todos executam de forma síncrona dentro da requisição HTTP (e dentro da transação de banco no reagendamento via API), somando latência e acoplamento de falha ao fluxo principal.
- Introduz fluxo de controle indireto que exige inspecionar `EventServiceProvider` para descobrir todos os efeitos colaterais disparados por uma mudança de status.
- **Needs Input:** As fontes não registram se há plano de transformar listeners futuros (como o envio real de notificação externa para a lista de espera, hoje restrito a `Log::info`) em jobs assíncronos na fila.

## Evidências

### Commits
- `8aad4ed` (`2022-10-04`): `feat: evento de mudança de status do agendamento` — cria `app/Events/AgendamentoStatusAlterado.php` e `Agendamento::alterarStatus()`, atualizando controllers do painel e da API.
- `9c5c3ab` (`2022-10-06`): `feat: listener registra mudanças de status no log` — cria `app/Listeners/RegistrarMudancaDeStatus.php` e registra o mapeamento em `app/Providers/EventServiceProvider.php`.
- `3f24942` (`2023-11-14`): `feat: avisa a lista de espera quando um agendamento é cancelado` — adiciona `app/Listeners/AvisarListaEspera.php` ao mesmo evento.

### Arquivos do repositório
- `app/Events/AgendamentoStatusAlterado.php` — evento de domínio disparado em mudanças de status.
- `app/Models/Agendamento.php` — método `alterarStatus()` que persiste e despacha o evento.
- `app/Providers/EventServiceProvider.php` — mapeamento explícito de listeners em `$listen` para `AgendamentoStatusAlterado`.
- `app/Listeners/RegistrarMudancaDeStatus.php` — listener de log de auditoria de status.
- `app/Listeners/AvisarListaEspera.php` — listener que marca `avisado_em` e registra log quando um agendamento é cancelado.

### Rastros
- **Needs Input:** Não há rastros em `contexto/` ou `docs/` sobre esta decisão; a reconstrução apoia-se integralmente no histórico do git e no código.
