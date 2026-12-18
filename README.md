# Arqueologia de Decisões — Horalis (Documentação Arquitetural Reconstruída com IA)

Este repositório contém a reconstrução das decisões arquiteturais da **Horalis** (2019–2025) e o retrato técnico da arquitetura atual no `HEAD`, produzidos como entrega do desafio **Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA** (módulo *Design Docs com IA* — [enunciado original no repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes)).

Todo o trabalho foi apoiado exclusivamente nas fontes primárias do repositório (código-fonte, histórico completo dos 163 commits do git e rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`), preservando o histórico base e todos os arquivos originais intocados.

---

## 1. Ferramentas de IA e Apoio Utilizadas

A condução seguiu uma arquitetura de **Harness Engineering** (separando produção, validação determinística e auditoria independente em contexto limpo), combinando as seguintes ferramentas:

| Ferramenta / Recurso | Papel no processo |
|----------------------|-------------------|
| **Antigravity (agente principal com acesso ao terminal e arquivos)** | Orquestração da investigação, leitura integral dos 163 commits (`git log --stat`, `git show`), leitura dos 8 rastros em `contexto/` e `docs/`, inspeção do código no `HEAD`, redação das ADRs, do índice Mermaid, do HLD e dos diagramas C4. |
| **Subagente Avaliador Independente (`research`, contexto limpo)** | Auditoria semântica cética de todas as ADRs, do índice, do HLD e dos diagramas C4 diretamente contra as fontes brutas (`git log -p`, `contexto/*`, `routes/`, `config/`), com foco em caçar alucinações, `Needs Input` ausentes, divergências ignoradas e desvios do `HEAD`. |
| **Referências dos plugins do curso (`devfullcycle/claude-mkt-place`)** | Base conceitual de MADR, linkagem de ADRs e C4-PlantUML (`adrs-management` e `diagrams-generator`), explicitamente adaptados para respeitar status em inglês, formato `AAAA-MM-DD`, marcação literal `Needs Input`, evidências de commit/caminho e uso do HLD + código no lugar de FDD. |
| **Script Python de Quality Gate determinístico (executado fora do repositório)** | Validação mecânica de todos os hashes (`git cat-file -e`), caminhos (`git log main --oneline -- <caminho>`), datas, simetria bidirecional de relações, bijectividade 1:1 entre metadados das ADRs e diagrama Mermaid, seções obrigatórias do HLD e protocolo em todas as setas do C2. |
| **PlantUML oficial (`plantuml.jar` via container Docker `eclipse-temurin:21-jre`)** | Compilação sintática (`java -jar plantuml.jar -checkonly "docs/c4/*.puml"`) de cada nível C4 assim que produzido e novamente após os ajustes da auditoria. |

---

## 2. Organização do Trabalho

O processo foi conduzido em **7 etapas sequenciais**, sempre conferindo o estado real do código antes de consolidar qualquer afirmação:

1. **Inventário forense das fontes:** leitura inicial de `contexto/LEIA-ME.md`, extração completa dos 163 commits (`git log --reverse --stat`), leitura integral dos demais 7 arquivos de rastros em ordem cronológica (`2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `2022-04-12-deploy-travado.md`, `2022-05-03-dpo-criptografia.md`, `2022-05-20-reuniao-tenancy.md`, `slack/arquitetura.md`, `slack/geral.md`) e inspeção completa do código no `HEAD` (`docker-compose.yml`, `composer.json`, `routes/`, `app/`, `config/`, `database/migrations/`).
2. **Triagem pela regra dos 3 Es, lacunas e divergências:** classificação de cada mudança histórica contra **Estrutural, Evidente e Estável**; separação de decisões compostas em ADRs atômicas (por exemplo, API REST `/api/v1` separada de Laravel Sanctum; anexos no S3 separados de sessões no Redis); mapeamento explícito de casos sem justificativa nas fontes (`Needs Input`) e conflitos entre fontes (divergência da ata de 2022-05-20 vs. Slack `#geral` de 2023-10-17).
3. **Redação das 13 ADRs em MADR (`docs/adrs/ADR-001` a `ADR-013`):** verificação prévia de caminhos históricos no git (incluindo arquivos removidos em refatorações antigas) para garantir 100% de evidências válidas.
4. **Índice, linha do tempo e grafo Mermaid (`docs/adrs/README.md`):** montagem da tabela cronológica, diagrama `flowchart TD` bijectivo com os metadados e registro de 9 candidatos avaliados e descartados pelos 3 Es.
5. **HLD (`docs/HLD.md`) e C4 níveis 1–3 (`docs/c4/horalis-c{1,2,3}.puml`):** retrato estrito do `HEAD` conferido diretamente no código, linkando apenas ADRs vigentes e compilando os diagramas com `plantuml.jar -checkonly`.
6. **Auditoria em duas camadas + correções:** execução do gate determinístico em Python + invocação de subagente avaliador independente em contexto limpo, seguida de uma rodada completa de correções e revalidação de todos os gates.
7. **Documentação do processo (`README.md`) e checagem final de restrições Git:** confirmação de ancestralidade do commit base (`683762f`) e de diff zerado fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`.

---

## 3. Prompts Escritos e Adaptados

Abaixo estão três dos prompts efetivamente utilizados durante a condução e auditoria do trabalho:

### Prompt 1 — Protocolo anti-alucinação e triagem MADR pelos 3 Es

```markdown
Analise integralmente os 163 commits do git e todos os arquivos de `contexto/` e `docs/`.
Para cada candidato a decisão arquitetural:
1. Aplique a regra dos 3 Es (Estrutural, Evidente, Estável). Itens que falharem (formatador,
   bugfix, tuning de timeout/gzip, upgrade rotineiro, refatoração local) NÃO viram ADR e vão
   para a lista de candidatos descartados com hash e justificativa.
2. Garanta atomicidade: 1 decisão = 1 ADR.
3. Antes de escrever qualquer justificativa, alternativa ou consequência, responda:
   "Qual commit, arquivo ou trecho de rastro prova isso?"
   Se as fontes não responderem, escreva literalmente `Needs Input` explicando o que falta saber.
4. Onde duas fontes discordarem sobre o motivo de uma decisão, registre ambas explicitamente
   e justifique qual fonte foi adotada.
5. Mantenha status em inglês (`Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`),
   data `AAAA-MM-DD` sustentada por commit ou rastro citado, e termos exatos de relação
   (`supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`) com link.
```

### Prompt 2 — Auditoria independente em contexto limpo (caça a alucinações e desvios do HEAD)

```markdown
Você é o Avaliador Independente do desafio "Arqueologia de Decisões" (Horalis).
Seja cético e implacável ao auditar `docs/adrs/ADR-*.md`, `docs/adrs/README.md`, `docs/HLD.md`
e `docs/c4/horalis-c{1,2,3}.puml` diretamente contra `git log -p`, `contexto/*`,
`docs/ARQUITETURA.md`, `docs/postmortems/*` e o código real no `HEAD`.

Reporte achados concretos (arquivo, linha, evidência real e severidade):
1. Alucinações: afirmações não provadas pelas fontes que deveriam ser `Needs Input`.
2. Falsos positivos pelos 3 Es: alguma ADR corre risco de ser considerada "não é matéria de ADR"?
3. Divergências entre fontes não registradas (além da economia no RDS vs. deploy na unificação).
4. Fidelidade ao HEAD no HLD e C4: algum resquício obsoleto (ex.: SMTP, Mailhog, schemas,
   Meilisearch), alguma ADR `Rejected`/`Superseded` linkada como vigente ou imprecisão de código?
```

### Prompt 3 — Geração de C4 a partir do HLD e do código real (adaptando o fluxo sem FDD)

```markdown
Como este repositório não possui FDD (e FDD e C4 nível 4 estão fora de escopo), use
`docs/HLD.md`, `docker-compose.yml`, `routes/`, `config/` e `app/` no `HEAD` como entrada para
gerar exclusivamente três arquivos PlantUML usando a biblioteca oficial C4 (`!include <C4/...>`):
- `docs/c4/horalis-c1.puml` (contexto: pessoas e sistemas externos atuais);
- `docs/c4/horalis-c2.puml` (containers atuais, com tecnologia/protocolo obrigatório em TODA `Rel`);
- `docs/c4/horalis-c3.puml` (componentes internos do container da aplicação Web/API).
Não inclua nenhum mecanismo descontinuado (e-mail/SMTP, Mailhog, Meilisearch, multi-schema).
Valide cada nível imediatamente com `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
```

---

## 4. Erros Concretos da IA Capturados e Corrigidos

A combinação do gate determinístico com a auditoria independente em contexto limpo capturou erros concretos que teriam comprometido a precisão factual da entrega:

### Erro 1 — Atribuição de intenção arquitetural de 2022 a boilerplate do Laravel 10 de 2023 (`ADR-012`)
- **O que a IA gerou errado:** Na primeira versão da ADR sobre eventos de domínio (`AgendamentoStatusAlterado`, datada de `2022-10-04`), a IA escreveu na seção *Decisão* que o time optou por *"mantendo `shouldDiscoverEvents()` desabilitado para tornar o mapeamento explícito"*.
- **Evidência que denunciou o erro:** Ao auditar `git log -p app/Providers/EventServiceProvider.php`, verificou-se que no commit `9c5c3ab` (`2022-10-06`) o método `shouldDiscoverEvents()` **nem sequer existia** no arquivo — ele só foi introduzido nove meses depois em `40d1dc9` (`2023-07-11`, `chore: upgrade para laravel 10 e php 8.2`) como boilerplate padrão do skeleton do Laravel 10.
- **Correção feita:** A cláusula inventada foi removida da [ADR-012](docs/adrs/ADR-012-eventos-de-dominio-mudanca-status-agendamento.md), mantendo apenas o fato comprovado pelo commit `9c5c3ab` (registro explícito dos listeners no array `$listen`).

### Erro 2 — Inferência indevida de "cadastro de pacientes pelo app mobile" e anacronismo sobre remoção do e-mail (`ADR-013`)
- **O que a IA gerou errado:** A partir da mensagem curta de Beatriz Nogueira no Slack (`"o aceite fica no cadastro do paciente no painel. no app entra na próxima versão"`), a IA redigiu nas consequências negativas que *"Pacientes cadastrados pelo app mobile inicialmente não tinham a opção de aceite de WhatsApp"*. Além disso, colocou a remoção de `EmailCanal` (`5b4aca3`) e `mailhog` (`9ca4b39`) dentro da decisão de `2023-09-12`.
- **Evidência que denunciou o erro:** `routes/api.php` comprova que **não existe endpoint de cadastro de paciente pelo app mobile** (apenas `/auth/token`, `/horarios` e `/agendamentos`), e `git show 16d93d2` (`2023-09-12`) mostra que `EmailCanal.php` não foi removido naquela data — ele inclusive recebeu o método `aceita()` naquele commit e só foi removido 3 meses depois (`5b4aca3`, `2023-12-05`).
- **Correção feita:** A [ADR-013](docs/adrs/ADR-013-whatsapp-cloud-api-principal-com-fallback-sms.md) foi reescrita para registrar fielmente que a opção de aceite (`aceita_whatsapp`) ficou inicialmente apenas no painel (com a opção no app prevista para versão seguinte) e que em `2023-09-12` o e-mail apenas saiu da cadeia padrão `['whatsapp', 'sms']`, movendo as remoções posteriores para a seção de consequências com `Needs Input`.

### Erro 3 — Inversão de bancos lógicos do Redis (`db 0` vs. `db 1`), menção a mecanismos extintos no HLD e `/health` fora do grupo esperado (`docs/HLD.md` e `horalis-c2.puml`)
- **O que a IA gerou errado:** No primeiro rascunho do `docs/HLD.md` e do `horalis-c2.puml`, a IA afirmou que os locks distribuídos de `withoutOverlapping()` ficavam no `db 1` do Redis, descreveu o envio ao Sentry como "assíncrono", afirmou que `GET /health` não tocava no Redis e incluiu links para a POC revertida do Meilisearch e uma nota listando mecanismos extintos no HLD.
- **Evidência que denunciou o erro:**
  - `config/cache.php` define `'connection' => 'cache'` (`db 1`) para cache/sessões, mas `'lock_connection' => 'default'` (**`db 0`**) para locks distribuídos (`withoutOverlapping()`).
  - `app/Providers/RouteServiceProvider.php` carrega `routes/web.php` (onde `GET /health` está definido) sob o grupo de middleware `web`, que executa `StartSession` — portanto toda sondagem a `/health` acessa o Redis.
  - `app/Exceptions/Handler.php` invoca `Integration::captureUnhandledException($e)` sincronamente no callback `reportable`, sem fila.
- **Correção feita:** Corrigidos `db 0`/`db 1` no [docs/HLD.md](docs/HLD.md) e no [docs/c4/horalis-c2.puml](docs/c4/horalis-c2.puml), ajustadas as descrições de Sentry e `/health`, e removidas do HLD a referência ao Meilisearch e a enumeração de componentes extintos.

### Erro 4 — Falsos positivos pelos 3 Es (Sentry e POC revertida de Scout/Meilisearch) e caminhos abreviados em `## Evidências`
- **O que a IA gerou errado:** A IA gerou ADRs para casos que não atendem aos 3 Es — a adoção do Sentry (`2bc64ae`, 4 arquivos / 31 linhas, reversão trivial) e a prova de conceito de busca com Laravel Scout + Meilisearch (revertida em 2023-06-06, inexistente no código atual) — além de citar nomes curtos de arquivos entre crases (como `` `Handler.php` `` e `` `EnviarLembretes.php` ``) em `## Evidências`.
- **Evidência que denunciou o erro:** O gate determinístico mostrou que `git log main --oneline -- Handler.php` retorna vazio (apenas o caminho completo `app/Exceptions/Handler.php` existe no git), e a revisão pelos 3 Es mostrou que tanto `2bc64ae` quanto a POC temporária revertida em `a9de541`, `307e564` e `c99efbb` falham no critério de estabilidade (e, no caso da POC, não alteram o sistema atual).
- **Correção feita:** Todos os caminhos citados nas ADRs foram normalizados para caminhos completos validados contra `git log main --oneline -- <caminho>`, o Sentry foi mantido apenas no HLD e nos diagramas C1–C3, e a POC de Scout/Meilisearch foi removida das ADRs e registrada na lista de candidatos descartados do índice (com renumeração da ADR do WhatsApp para `ADR-013`), resultando em 13 ADRs sólidas e sem falsos positivos.

---

## 5. Onde Está Cada Parte da Entrega e Ordem Sugerida de Leitura

Para um novo desenvolvedor ou agente de IA entender a Horalis do zero — primeiro o estado atual e depois o porquê histórico de cada escolha — recomenda-se a seguinte ordem de leitura:

1. **Visão atual do sistema (o que existe hoje no `HEAD`):**
   - [docs/HLD.md](docs/HLD.md) — High Level Design completo em 10 seções (objetivo técnico, arquitetura geral, componentes, fluxos de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos), com links para as ADRs vigentes.
   - [docs/c4/horalis-c1.puml](docs/c4/horalis-c1.puml) — Diagrama C4 Nível 1 (Contexto: pessoas e sistemas externos atuais).
   - [docs/c4/horalis-c2.puml](docs/c4/horalis-c2.puml) — Diagrama C4 Nível 2 (Containers atuais e tecnologias/protocolos de cada relação).
   - [docs/c4/horalis-c3.puml](docs/c4/horalis-c3.puml) — Diagrama C4 Nível 3 (Componentes internos do container da Aplicação Web e API).
2. **Histórico de decisões arquiteturais (2019–2025):**
   - [docs/adrs/README.md](docs/adrs/README.md) — Porta de entrada com a linha do tempo cronológica, grafo Mermaid de relações e os 9 candidatos avaliados e descartados pela regra dos 3 Es.
   - `docs/adrs/ADR-001-*.md` até `docs/adrs/ADR-013-*.md` — As 13 ADRs individuais em formato MADR, com evidências verificadas, marcações `Needs Input` e divergências registradas.
3. **Fontes históricas originais (preservadas intactas para auditoria):**
   - [contexto/LEIA-ME.md](contexto/LEIA-ME.md), `contexto/atas/`, `contexto/emails/`, `contexto/slack/`, [docs/ARQUITETURA.md](docs/ARQUITETURA.md) (retrato histórico de 2019) e [docs/postmortems/2022-04-12-deploy-travado.md](docs/postmortems/2022-04-12-deploy-travado.md).
