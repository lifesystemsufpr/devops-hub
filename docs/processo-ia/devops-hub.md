# processo-IA — devops-hub (fundação)

> Repositório de **fundação**: ele **provê** a automação que os demais consomem. Aqui o "como fazer" é
> **como manter e operar** o motor de CI/gate. **Não contém código.** Task: [86e1tmk1q](https://app.clickup.com/t/86e1tmk1q).

## 1. Contexto do repo

- **Stack:** TypeScript / pnpm. Monorepo: `scripts/` (automação), `dashboard/` (Next.js), `demo/` (pipeline).
- **Teste hoje:** **Vitest** com testes presentes (`scripts/config-utils.test.ts`, `demo/pipeline/generator.test.ts`,
  `demo/src/pricing.test.ts`). Já segue o próprio padrão.
- **CI:** `ci.yml` próprio (lint/typecheck/test) **e** os **workflows reutilizáveis** que os outros 7 repos usam.

## 2. Papel no processo-IA

Este repo **é a automação**. Os outros documentos apontam para artefatos daqui:

- **Workflows reutilizáveis:** `.github/workflows/ci-node-backend.yml`, `ci-node-frontend.yml`,
  `ci-node-mobile.yml`, `ci-kotlin.yml` — a lógica de Lint/Typecheck/Unit tests/Build vive aqui; cada repo
  só consome via um `ci.yml` de ~10 linhas.
- **Fonte da verdade dos repos:** [`scripts/repos.config.ts`](../../scripts/repos.config.ts) —
  package manager, **thresholds de cobertura** (auth 60 · backends 50 · frontends 40 · mobile/kotlin 30) e
  `requiredChecks` por repo.
- **Bootstrap:** `scripts/bootstrap-repo.ts` aplica `ci.yml` + CODEOWNERS + templates (1 PR/repo).
- **Gate de cobertura:** o job de teste lê `coverage/coverage-summary.json` (reporter `json-summary`).
- **Apoio:** `scripts/print-ci.ts` (debug/regeneração de workflow), `demo/` (pipeline spec→testes→PR→CI).
- **Validações de runtime (a hospedar aqui):** o **job `e2e`** a ser adicionado em `ci-node-frontend.yml`
  (Playwright headless, gate por PR) e o **workflow reutilizável `nav-check.yml`** (dispatcher Claude
  headless + Playwright MCP, irmão de `pipeline.yml`) que posta o relatório QA no PR e arquiva em
  `docs/processo-ia/`. Detalhe em [validacoes-automaticas.md](validacoes-automaticas.md).

## 3. Como manter (o "como fazer" aqui)

1. **Ajustar thresholds em rampa:** conforme cada repo ganha testes, subir o `coverageThreshold` em
   `repos.config.ts` (config-only) e regenerar o `ci.yml` afetado com `print-ci.ts`.
2. **Reconciliar `requiredChecks`:** após o 1º run real de um repo, conferir os **nomes exatos** dos checks
   (ex.: `ci / Lint`) e alinhar em `repos.config.ts` — senão a branch protection trava merge.
3. **Evoluir os reutilizáveis com cuidado:** uma mudança em `ci-node-*.yml` afeta todos os consumidores —
   validar no `demo/` e num repo piloto antes de propagar.
4. **Próprio CI verde:** `pnpm lint && pnpm typecheck && pnpm test` antes de qualquer PR aqui.

## 4. Code review

- PRs deste repo passam por [`review-pr`](https://github.com/lifesystemsufpr/ai-toolkit/blob/main/source/skills/review-pr.md). Atenção especial a
  mudanças em workflow reutilizável (impacto cross-repo) — tratar como contrato.

## 5. Guard-rails

- Não commitar segredos; o token do dashboard/Actions vive como secret (Vercel/Actions), nunca no versionamento.
- Mudança em reutilizável que afete repo clínico → validar com rigor antes de propagar.
