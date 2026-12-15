# ADR-005: Expor API REST versionada na URL (/api/v1) no mesmo monólito para o app do paciente

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em fevereiro de 2021, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do aplicativo mobile do paciente (consultar horários livres, agendar, listar agendamentos e cancelar). Como até então toda a aplicação era renderizada em Blade ([ADR-001](ADR-001-monolito-laravel-com-blade.md)), era necessário definir o estilo, a hospedagem e a estratégia de versionamento da API consumida pelo aplicativo.

Como aplicativos distribuídos nas lojas (Apple/Google) não permitem forçar atualização imediata — havendo pacientes que permanecem meses com versões antigas instaladas — a API precisava evitar quebras de contrato retroativas.

Nota histórica: o documento `docs/ARQUITETURA.md` (julho de 2019) listava nos "Próximos passos" uma API GraphQL e a separação da agenda em um microsserviço em 2020. Na prática, em 2021 optou-se por REST dentro do próprio monólito.
- **Needs Input:** Os rastros recuperados não registram por que os planos de 2019 de usar GraphQL e extrair um microsserviço de agenda foram abandonados em favor de REST dentro do monólito.

## Opções Consideradas

- **Opção 1 — API REST dentro do mesmo monólito Laravel (`routes/api.php`) com versão explícita na URL (`/api/v1/...`):** facilita visualização nos logs, simplifica roteamento no Laravel e permite que o app mobile configure apenas uma URL base, preservando versões antigas vivas caso seja necessária uma `/api/v2`.
- **Opção 2 — Versionamento por cabeçalho HTTP (header):** levantada por Marcos Teixeira como mais "correta" segundo purismo REST, mas descartada por Beatriz Nogueira e Rafael Lima por piorar a legibilidade em logs e adicionar atrito de roteamento frente à simplicidade da versão na URL.
- **Needs Input:** As fontes não registram se GraphQL ou um microsserviço separado chegaram a ser reavaliados formalmente em fevereiro de 2021 antes de fechar REST no monólito.

## Decisão

Construir a interface para o aplicativo do paciente como uma **API REST em JSON dentro do mesmo monólito Laravel** (`routes/api.php` e `app/Http/Controllers/Api/V1/`), adotando **versionamento explícito no caminho da URL (`/api/v1/...`)**.

## Consequências

### Positivas
- Reaproveitou modelos, regras de negócio, acesso a dados e infraestrutura do monólito sem introduzir a complexidade operacional de um novo serviço.
- Facilitou diagnóstico em logs e roteamento de endpoints, permitindo manter estabilidade de contrato de longo prazo (em agosto de 2023, o app 3.0 continuava consumindo `/api/v1` sem precisar criar `v2`).
- Permitiu evoluir o contrato de forma retrocompatível (por exemplo, paginação em `1cd87ff` e reagendamento via campo opcional `reagendar_de` em `09c6423`).

### Negativas
- Compartilha processo, banco de dados e ciclo de deploy com o painel web Blade; incidentes de deploy no monólito impactam simultaneamente painel e app (como ocorrido em 2022-04-12).
- Exige disciplina contínua para não introduzir breaking changes em `/api/v1`, sob pena de quebrar instalações antigas do aplicativo nas lojas.

## Evidências

### Commits
- `c1f87bc` (`2021-03-09`): `feat(api): horários livres do profissional` — cria `app/Http/Controllers/Api/V1/HorarioController.php`.
- `5d1b376` (`2021-03-11`): `feat(api): agendamentos do paciente` — cria `app/Http/Controllers/Api/V1/AgendamentoController.php` e `app/Http/Resources/AgendamentoResource.php`.
- `b267361` (`2021-03-17`): `feat(api): cancelamento pelo app` — adiciona `DELETE /api/v1/agendamentos/{id}`.
- `4f09b9c` (`2021-03-23`): `test(api): endpoints da v1` — adiciona suíte de testes da API v1.
- `09c6423` (`2024-01-16`): `feat(api): reagendamento pelo app` — evolui `POST /api/v1/agendamentos` de forma retrocompatível.

### Arquivos do repositório
- `routes/api.php` — define o prefixo `v1` e os endpoints REST da API do paciente.
- `app/Http/Controllers/Api/V1/HorarioController.php` — consulta de horários livres.
- `app/Http/Controllers/Api/V1/AgendamentoController.php` — listagem, criação, reagendamento e cancelamento.
- `app/Http/Resources/AgendamentoResource.php` — serialização JSON padronizada do contrato v1.

### Rastros
- `contexto/slack/arquitetura.md` (`2021-02-17` a `2021-03-24`, Rafael Lima, Beatriz Nogueira, Marcos Teixeira) — registra a decisão por REST no monólito, versão na URL (`/api/v1`), descarte do versionamento em header e entrada em produção em 2021-03-24; também confirma em `2023-08-01` que o app 3.0 seguiu usando `/api/v1`.
- `docs/ARQUITETURA.md` (`2019-07`, Rafael Lima) — registra os planos iniciais (não concretizados) de GraphQL e microsserviço de agenda.
