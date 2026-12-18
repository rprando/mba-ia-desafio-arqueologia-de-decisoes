# ADR-013: Adotar WhatsApp via Meta Cloud API direta como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Amends:** [ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md)
- **Depends on:** [ADR-003](ADR-003-fila-redis-e-worker-para-lembretes.md)

## Contexto

Embora a adoção de SMS via Twilio ([ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md)) tenha melhorado a taxa de entrega frente ao e-mail, em 2023 o SMS continuava caro por mensagem e com leitura significativamente inferior à do WhatsApp, mantendo a taxa de faltas em 18% nas clínicas antes do piloto.

Um piloto conduzido em 40 clínicas durante julho e agosto de 2023 com envio de lembretes por WhatsApp reduziu a taxa de faltas de **18% para 11%**. Como o envio via WhatsApp requer consentimento do paciente (`aceita_whatsapp`) e pode falhar ou não se aplicar a pacientes sem aceite, era necessário manter um canal de contingência. Aproveitando a interface `CanalLembrete` estabelecida em 2020 ([ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md)), o time estendeu a estratégia de canais para priorizar WhatsApp com fallback automático para SMS.

## Opções Consideradas

- **Opção 1 — Integração direta com a Meta WhatsApp Cloud API como canal principal + fallback automático para SMS Twilio (`CanalComFallback`) + opt-in `aceita_whatsapp`:** utiliza template aprovado no gerenciador da Meta com uma chamada HTTP direta por lembrete, evita intermediários extras sobre dados de pacientes e preserva o SMS para pacientes sem opt-in ou em falha do WhatsApp.
- **Opção 2 — Permanecer apenas com SMS via Twilio:** descartada porque o custo unitário do SMS é elevado e a taxa de leitura é baixa (18% de faltas vs. 11% no piloto com WhatsApp).
- **Opção 3 — Contratar um BSP (Business Solution Provider) intermediário para WhatsApp:** dois BSPs foram avaliados por Juliana Prado e descartados por dois motivos: (1) cobram margem adicional por mensagem em cima da tarifa da Meta e (2) acrescentam mais um intermediário armazenando dados de pacientes (preocupação de privacidade/LGPD).

## Decisão

Emendar a arquitetura de canais de lembrete ([ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md)) para:
- implementar o canal `WhatsAppCloud` consumindo diretamente a **Meta Graph / WhatsApp Cloud API** (`https://graph.facebook.com/{versao_api}/{phone_number_id}/messages`) com template aprovado (`lembrete_consulta`);
- adicionar a flag de opt-in `pacientes.aceita_whatsapp` (padrão `false`) verificada no método `CanalLembrete::aceita()`;
- compor os canais em cadeia ordenada (`['whatsapp', 'sms']` em `config/lembretes.php`) por meio de `CanalComFallback` e `FabricaDeCanais`: tenta WhatsApp se o paciente deu aceite e tem telefone; caso contrário ou em erro HTTP, faz fallback automático para SMS Twilio, deixando o canal legado de e-mail fora da cadeia ativa.

## Consequências

### Positivas
- Reduziu a taxa de faltas de 18% para 11% no piloto com 40 clínicas.
- Evitou taxas de intermediação de BSPs e reduziu a superfície de terceiros com acesso a dados de pacientes.
- Validou o desenho da interface `CanalLembrete` da [ADR-004](ADR-004-interface-canais-lembrete-e-sms-twilio.md): a introdução do WhatsApp e da cadeia de fallback exigiu mínimas alterações no job `EnviarLembreteAgendamento`.
- Com o e-mail fora da cadeia ativa, o código legado de lembrete por e-mail foi posteriormente descontinuado (`app/Lembretes/Canais/EmailCanal.php` removido em `5b4aca3` em 2023-12-05 e o serviço Mailhog removido do `docker-compose.yml` em `9ca4b39` em 2024-06-11).

### Negativas
- Introduz dependência da gestão direta de templates aprovados, token e versionamento da Meta Graph API (`v18.0`), sem camada de abstração comercial de um BSP.
- Mantém duas integrações de mensageria externas ativas em produção (Meta WhatsApp Cloud API e Twilio SMS), exigindo monitoramento e gestão de credenciais de ambas.
- Na release de lançamento, a configuração do aceite de WhatsApp (`aceita_whatsapp`) estava disponível apenas no cadastro do paciente no painel da clínica; a opção no app do paciente ficou prevista para a versão seguinte.
- **Needs Input:** Os rastros não documentam o motivo nem eventual comunicação prévia às clínicas na remoção definitiva de `EmailCanal` (`5b4aca3`, dezembro de 2023) e `mailhog` (`9ca4b39`, junho de 2024).

## Evidências

### Commits
- `174d1ba` (`2023-09-05`): `feat: canal de whatsapp pela cloud api` — cria `app/Lembretes/Canais/WhatsAppCloud.php` e configurações em `config/lembretes.php`.
- `e1dc55f` (`2023-09-06`): `feat: opt-in de whatsapp no cadastro do paciente` — adiciona coluna `aceita_whatsapp` em `pacientes`.
- `16d93d2` (`2023-09-12`): `feat: whatsapp como canal principal com fallback para sms` — cria `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/FalhaNoEnvioDoLembrete.php` e define `canais => ['whatsapp', 'sms']`.
- `0e38e8f` (`2023-09-19`): `test: fallback dos canais de lembrete` — adiciona `tests/Unit/CanalComFallbackTest.php`.
- `5b4aca3` (`2023-12-05`): `chore: remove canal de e-mail dos lembretes` — remove `app/Lembretes/Canais/EmailCanal.php`.
- `9ca4b39` (`2024-06-11`): `chore: remove mailhog do compose` — remove serviço Mailhog do `docker-compose.yml`.

### Arquivos do repositório
- `app/Lembretes/Canais/WhatsAppCloud.php` — cliente HTTP direto para a Meta WhatsApp Cloud API.
- `app/Lembretes/CanalComFallback.php` — cadeia de fallback entre canais (`whatsapp` → `sms`).
- `app/Lembretes/FabricaDeCanais.php` — instancia a cadeia configurada (com wrapper `LogCanal` quando driver é `log`).
- `config/lembretes.php` — define ordem `['whatsapp', 'sms']` e configurações de Meta Cloud API e Twilio.
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php` — adiciona opt-in `aceita_whatsapp`.
- `app/Lembretes/Canais/EmailCanal.php` — removido em `5b4aca3`.

### Rastros
- `contexto/slack/geral.md` (`2023-09-12`, Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado, Beatriz Nogueira, Thiago Fonseca) — registra a entrada em produção em todas as clínicas, os resultados do piloto (18% → 11%), o opt-in `aceita_whatsapp` e o descarte de ficar só no SMS ou contratar BSPs.
