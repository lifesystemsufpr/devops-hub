# Nav-check — ivcf-front (varredura de navegação por IA)

> Skill `nav-check` do ai-toolkit, executada com Playwright sobre o `npm run dev`
> (Vite, http://localhost:5173). Formato igual ao QA manual do time (cenário →
> esperado → obtido). Data: 2026-06-14.

## Resumo

| Rota | Console (erros) | Render | Resultado |
|---|---|---|---|
| `/` (home) | 0 | dialog IVCF-20 + layout | ✅ |
| `/login` | 0 | formulário de login | ✅ (2 ressalvas) |
| `/register` | 0 | formulário de cadastro | ✅ |
| `/rota-inexistente` (404) | 0 (2 warnings) | **tela em branco** | ❌ achado |

Nenhum erro de console JavaScript nas rotas reais — boa base. Os achados são de
**navegação/UX/acessibilidade**, não de crash.

## Achados (viram itens de backlog, não fix silencioso)

1. **404 sem tela** — `/rota-inexistente` renderiza **página em branco**; o router
   emite `No routes matched location`. Falta uma rota catch-all (`path="*"`) com uma
   tela de "página não encontrada". Impacto: usuário que erra a URL vê tela branca.
2. **Link morto no login** — "Esqueci minha senha" aponta para `href="#"` (não navega).
   O backend (auth-service) já tem o fluxo de recuperação de senha — falta ligar o link
   à tela/rota correspondente.
3. **Título de página genérico** — todas as rotas têm `<title>frontend</title>`. Para
   acessibilidade (leitores de tela) e histórico do navegador, definir título por página
   (ex.: "Login · IVCF-20").
4. **Rótulos de formulário** — os campos de CPF/senha aparecem como elementos genéricos
   no snapshot de acessibilidade; conferir associação `label`/`aria-label` (regra
   30-frontend: consultar por papel/rótulo). Público idoso torna isso prioritário.

## Evidências

![Home](img/navcheck-home.png)
![Login](img/navcheck-login.png)

## Como reproduzir

```bash
cd ivcf-front && npm run dev          # sobe em http://localhost:5173
# noutro terminal, a skill nav-check varre as rotas com Playwright e captura
# console/rede + screenshots por rota.
```
