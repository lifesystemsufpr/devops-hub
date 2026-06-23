# processo-IA — Validações automáticas (runtime / navegador)

> Como automatizar a **validação de runtime no navegador** — varredura de navegação, erros de
> console/rede, telas quebradas, links mortos e acessibilidade — com **Chrome DevTools / Playwright
> dirigidos por LLM** (Cursor ou Claude) e com **Playwright determinístico no CI**.
> Documento de orientação (o "como"). **Não contém código.** Task: [86e1tmk1q](https://app.clickup.com/t/86e1tmk1q).

Complementa os testes unitários/de componente (que rodam sem navegador) com o que só aparece com o app
**de pé**: rota que abre em branco, 404 sem tela, link que não navega, erro de console/rede, título
genérico, rótulo de formulário inacessível. Aplica-se aos **2 frontends web** — para mobile, ver §6.

## 1. O que já existe (não recriar)

- **Skill [`nav-check`](https://github.com/lifesystemsufpr/ai-toolkit/blob/main/source/skills/nav-check.md)** — sobe `npm run dev`, varre as rotas
  com **Playwright/Chrome DevTools**, captura console/rede + screenshots e gera **relatório no formato de
  QA do time** (cenário → esperado → obtido). É **verificação**: achados viram backlog/issue, nunca fix silencioso.
- **POC já provado** no ivcf-front: [nav-check-ivcf-front.md](../../docs/processo-ia/nav-check-ivcf-front.md)
  (0 erros de console; 4 achados de UX/a11y). Falta **automatizar o gatilho** e **commitar uma suíte e2e**.
- **CI de frontend** ([`ci-node-frontend.yml`](../../.github/workflows/ci-node-frontend.yml)) hoje
  só faz lint/typecheck/unit/build — **sem passo de navegador**.
- **Dispatcher** já existe como molde: [`pipeline.yml`](../../.github/workflows/pipeline.yml)
  (`workflow_dispatch` que roda um agente no Actions e abre PR).

## 2. Modelo recomendado — duas camadas complementares

### Camada 1 — Gate determinístico (Playwright e2e no CI)
Specs `@playwright/test` + `playwright.config.ts` **commitados** por frontend, cobrindo os fluxos centrais
(login, abrir lista, abrir um detalhe, completar o fluxo principal). Um **novo job `e2e`** no
`ci-node-frontend.yml` roda headless **em todo PR** e **bloqueia o merge** se um fluxo central quebrar.
A IA **autora os specs uma vez** (via [`generate-tests`](https://github.com/lifesystemsufpr/ai-toolkit/blob/main/source/skills/generate-tests.md));
depois roda **sem LLM** — barato, estável, é o gate "duro".

### Camada 2 — Varredura exploratória por LLM (nav-check)
A skill `nav-check` dirige um **navegador real** e pega o que asserção fixa não pega (tela branca, link
morto, título genérico, 404 sem catch-all, a11y). Driver:
- **Playwright MCP** → em **CI headless** (sem display).
- **Chrome DevTools MCP** → em **sessão local interativa** (inspeção ao vivo, mais rica para depurar).

Saída = **relatório QA** (igual ao POC). **Não** é gate duro: alimenta backlog/issue e a apresentação.

> As duas se somam: a Camada 1 garante que o essencial não regrediu; a Camada 2 descobre problemas novos
> e gera o relatório no padrão do time.

## 3. Gatilho — a forma mais automatizada (e as alternativas)

| Caminho | Como dispara | Custo | Código sai da rede? | Esforço | Melhor para |
|---|---|---|---|---|---|
| **★ GitHub Actions + Claude headless** | **automático em todo PR** de frontend | sem licença por pessoa | **não** (roda no Actions) | médio (1 workflow) | **gate de validação por PR (recomendado)** |
| ClickUp↔Cursor nativo | humano **atribui/menciona** a task ao agente Cursor | conta Cursor paga (por uso) | sim (nuvem Cursor) | ~zero (nativo) | disparo pelo time (PM/dev) em repo **não-sensível** |
| Cursor SDK self-hosted | orquestração custom (ClickUp MCP + GitHub MCP) | por uso/token | **não** (self-hosted) | alto (beta → fixar versão) | repos **clínicos/sensíveis** |

### ★ Recomendado — Actions + Claude headless (`nav-check.yml`)
Novo workflow reutilizável no devops-hub, **irmão do `pipeline.yml`**. Em PR de frontend:
1. Sobe o app (`npm run dev`/preview) e descobre a porta.
2. Roda a skill `nav-check` via **`claude` CLI headless** com **Playwright MCP** (auth já existente, sem API key nova).
3. **Posta o relatório QA como comentário no PR** e arquiva em `devops-hub/docs/processo-ia/`.

Por que é o mais automatizado: **gatilho determinístico por PR** (evento do GitHub, zero ação humana),
**sem custo por assento**, reusa a infra do Actions + a skill + a autenticação que já temos. Autoria do
workflow segue a skill [`write-github-workflow`](https://github.com/lifesystemsufpr/ai-toolkit/blob/main/source/skills/write-github-workflow.md)
(padrão hub-and-spoke: lógica no devops-hub, chamada fina no repo).

### Alternativa A — ClickUp↔Cursor nativo
Atribui/menciona a task ao **agente de nuvem do Cursor**; ele lê os `.cursor/rules` commitados (incluindo
o guard-rail de saúde), roda a varredura e **comenta o resultado na própria task**. Plumbing ~zero e
amigável ao time (PM/dev dispara), mas é **human-triggered por task**, roda na **nuvem do Cursor** (código
sai da rede) e exige **conta de serviço paga**. Usar em repos **não-sensíveis**. (Ref.: `conhecimento-projeto.md` §5/§7.)

### Alternativa B — Cursor SDK self-hosted
Orquestração custom lendo a task no **ClickUp (MCP)** e o repo no **GitHub (MCP)**, dirigindo Playwright,
com **código e execução dentro da rede**. Maior esforço (SDK em beta → fixar versão), reservado aos
**repos clínicos/sensíveis** onde o código não pode sair. (Ref.: `conhecimento-projeto.md` §5.)

## 4. Aplicabilidade por repositório

### ivcf-front (Vite, `http://localhost:5173`)
Rotas reais (de [`client.routes.ts`](https://github.com/lifesystemsufpr/ivcf-front/blob/main/src/core/configs/client.routes.ts)):
`/login`, `/register`, `/forgot-password`, `/dashboard`, `/participants`, `/participants/:id`,
`/ivcf`, `/ivcf/new/instructions`, `/ivcf/new/assessment`, `/ivcf/result/:id`, `/admin/reports`, `/profile`.
- **Camada 1:** e2e dos fluxos login → dashboard → nova avaliação IVCF → resultado.
- **Camada 2:** POC **já feito**; converter os 4 achados (404 em branco, link "esqueci senha" morto,
  título genérico, rótulos de form) em itens de backlog + asserções e2e, e ligar o `nav-check.yml`.

### tecnoaging-front (Next, `http://localhost:3000`)
Rotas por papel (app router): `(auth)/login`, `(admin)/*`, `(manager)/*`, `(researcher)/*`,
`(tests)/5tsts/[id]`, `(tests)/30sts/[id]`, `/profile`.
- **Camada 1:** e2e de login (NextAuth) + abrir cada home por papel + abrir um teste 5TSTS/30STS.
- **Camada 2:** POC **ainda não feito** — rodar `nav-check` por papel e gerar o primeiro relatório.

## 5. Guard-rails

- nav-check e e2e **não alteram código de produto** — são verificação; bug vira relatório/issue.
- Fluxos clínicos (resultado IVCF-20; telas TUG/5TSTS) são exercitados **read-only**, sem alterar lógica.
- **Sem dado real de paciente** em fixtures/credenciais de teste — usar contas/dados sintéticos.
- Segredos do CI via `secrets: inherit`; nunca token no versionamento.
- Repo **clínico/sensível** → preferir a Alternativa B (self-hosted); nuvem Cursor só em repo não-sensível.

## 6. Mobile (fora do escopo de navegador)

`ivcf-mobile` (RN) e `equilibrium-mobile` (Android) **não rodam em navegador** — nav-check/Playwright não
se aplica. O análogo de validação de runtime é **Maestro** ou **Detox** (React Native) e **Espresso**
(Android — já presente no equilibrium-mobile). Fica como evolução futura, com o mesmo princípio: gate
determinístico no CI + varredura exploratória dirigida por IA. Ver [ivcf-mobile.md](https://github.com/lifesystemsufpr/ivcf-mobile/blob/main/docs/processo-ia.md) e
[equilibrium-mobile.md](https://github.com/lifesystemsufpr/equilibrium-mobile/blob/main/docs/processo-ia.md).

## 7. Passo a passo "como fazer"

1. **Camada 1 (gate):** autorar specs Playwright dos fluxos centrais via `generate-tests`; documentar/abrir
   PR adicionando o job `e2e` ao `ci-node-frontend.yml` (no devops-hub) — com OK.
2. **Camada 2 (exploratória):** documentar/abrir PR do workflow `nav-check.yml` (Claude headless + Playwright MCP).
3. Rodar a varredura nos 2 frontends; arquivar relatórios em `devops-hub/docs/processo-ia/` e comentar no PR.
4. Converter achados em backlog/issues (e em asserções e2e quando fizer sentido).
5. **Alternativas:** habilitar ClickUp↔Cursor nativo para disparo pelo time (repos não-sensíveis); reservar
   Cursor SDK self-hosted para os repos clínicos.
6. **Merge de qualquer peça em repo de produto só com OK humano.**
