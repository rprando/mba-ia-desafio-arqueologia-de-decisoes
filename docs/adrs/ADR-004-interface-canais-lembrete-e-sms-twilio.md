# ADR-004: Abstrair canais de lembrete com interface CanalLembrete e adotar SMS via Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Depends on:** [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)
- **Amended by:** [ADR-014](ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)

## Contexto

Em março de 2020, seis clínicas relataram à CEO Helena Duarte que pacientes não liam os lembretes por e-mail; na Odonto Vila Mariana, a taxa de faltas chegou a 22% em fevereiro. As clínicas passaram a pedir envio por SMS e também manifestaram interesse futuro em WhatsApp.

Até então, o job `EnviarLembreteAgendamento` (introduzido pela [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)) estava acoplado diretamente ao envio por e-mail (`App\Mail\LembreteConsulta`).

## Opções Consideradas

- **Opção 1 — Criar interface `CanalLembrete` e adotar SMS por provedor externo (Twilio):** desacopla o job do mecanismo concreto de entrega, transforma o e-mail em uma implementação da interface, adiciona o canal SMS via API REST do Twilio (escolhido por Rafael Lima pela API simples e disponibilidade de número brasileiro) e prepara a arquitetura para futuros canais como WhatsApp; configuração de canal global inicialmente via `.env`.
- **Opção 2 — Manter apenas e-mail melhorando texto e frequência (24h e 2h antes):** sugerida por Marcos Teixeira, mas descartada por Helena Duarte e Rafael Lima porque o problema não era o horário do disparo, e sim o fato de pacientes não abrirem e-mails.
- **Opção 3 — Adotar WhatsApp diretamente em 2020:** descartada naquele momento porque a integração oficial do WhatsApp era avaliada pelo time como muito burocrática em 2020, enquanto SMS podia ser entregue rapidamente.
- **Opção 4 — Escolha de canal configurável por clínica no painel:** levantada por Juliana Prado e adiada por Rafael Lima em favor de configuração global simples no `.env`.
- **Needs Input:** Os rastros não registram se outros provedores de SMS concorrentes (como Zenvia, AWS SNS ou Vonage/Nexmo) foram comparados ao Twilio antes da contratação.

## Decisão

Desacoplar o envio de lembretes por meio da interface `App\Lembretes\CanalLembrete` (vinculada no container de injeção de dependência em `AppServiceProvider`), transformar o envio de e-mail em uma implementação dessa interface (`EmailCanal`) e adotar **SMS via Twilio** (`SmsTwilio`) como novo canal de entrega configurado via `config/lembretes.php` e `.env`.

## Consequências

### Positivas
- Desacoplou o job `EnviarLembreteAgendamento` dos provedores externos, facilitando testes automatizados e permitindo adicionar posteriormente o canal `LogCanal` (para desenvolvimento local) e o canal WhatsApp com fallback ([ADR-014](ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)) praticamente sem alterar o job.
- Reduziu a dependência da leitura de e-mails pelos pacientes com entrega rápida em produção (piloto nas 3 clínicas parceiras em 2020-03-16).

### Negativas
- Introduziu custo variável por mensagem enviada ("uns centavos" por SMS) e dependência de disponibilidade de um provedor HTTP externo (Twilio).
- A taxa de faltas ainda permaneceu relevante (18% no piloto medido em 2023) e o custo por SMS motivou posteriormente a emenda da [ADR-014](ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md) para priorizar WhatsApp e manter SMS como fallback.
- A ausência de seleção por clínica exigiu configuração única global via ambiente.
- **Needs Input:** A planilha com o custo unitário exato por SMS mencionada por Marcos Teixeira no Slack (`2020-03-11`) não foi exportada nos rastros.

## Evidências

### Commits
- `850b301` (`2020-03-10`): `interface de canal pros lembretes` — cria `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` e remove `app/Mail/LembreteConsulta.php`.
- `8aad430` (`2020-03-12`): `canal de sms (twilio)` — implementa `app/Lembretes/Canais/SmsTwilio.php` e cria `config/lembretes.php`.
- `ecca671` (`2020-03-16`): `config dos lembretes no env` — expõe configuração dos canais no `.env.example`.
- `8e6ba6a` (`2020-07-08`): `canal log pros lembretes em dev` — adiciona `app/Lembretes/Canais/LogCanal.php`.

### Arquivos do repositório
- `app/Lembretes/CanalLembrete.php` — contrato dos canais de lembrete.
- `app/Lembretes/Canais/SmsTwilio.php` — implementação de SMS via API HTTP do Twilio.
- `app/Lembretes/Canais/EmailCanal.php` — implementação de e-mail sob a interface (removida posteriormente em `5b4aca3`).
- `app/Lembretes/Canais/LogCanal.php` — implementação de log para desenvolvimento.
- `app/Providers/AppServiceProvider.php` — registra o binding da interface `CanalLembrete`.
- `config/lembretes.php` — configurações de canais e credenciais.

### Rastros
- `contexto/slack/arquitetura.md` (`2020-03-10` a `2020-03-16`, Helena Duarte, Rafael Lima, Juliana Prado, Marcos Teixeira) — registra a taxa de 22% de faltas, o descarte de manter só e-mail e WhatsApp imediato, a escolha do Twilio e a criação da interface `CanalLembrete`.
- `contexto/slack/geral.md` (`2023-09-12`, Marcos Teixeira e Juliana Prado) — confirma posteriormente que a interface criada em 2020 permitiu plugar WhatsApp e fallback quase sem alterar o job.
