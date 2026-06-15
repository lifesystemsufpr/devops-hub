# Code review por IA — exemplo (auth-service)

> Parecer gerado aplicando a regra `75-code-review` + skill `review-pr` do ai-toolkit
> sobre o auth-service durante a geração de testes. Demonstra o formato: veredito +
> achados priorizados por `arquivo:linha`. Não substitui o revisor humano — aumenta o sinal.

## Veredito: aprovar com ressalvas

A geração de testes não mudou código de produto; o parecer abaixo é sobre o **código
existente** que os testes exercitaram (achados para o time do auth-service).

## Achados

| # | Severidade | Local | Achado |
|---|---|---|---|
| 1 | **bloqueio** | `users/user.service.ts:33-44,59-68` | `createUser` lança `ConflictException` (409) para CPF/e-mail duplicado **dentro do try**; o `catch` reembrulha em `InternalServerErrorException` (500). A exceção de negócio é mascarada — o cliente recebe 500 em vez de 409. **Correção:** mover as checagens de duplicidade para fora do try, ou re-lançar `HttpException` no catch (`if (err instanceof HttpException) throw err;`). Coberto por `it.failing` na suíte. |
| 2 | atenção | `auth/auth.service.ts` (recovery) | Bom: `initiatePasswordRecovery` responde mensagem genérica e não revela se o e-mail existe (anti-enumeração). Mantido sob teste para não regredir. |
| 3 | atenção | guard-rail | Nenhum dado de paciente/PII em fixtures de teste; nenhuma alteração em cálculo clínico (IVCF-20). Conforme regra 80-healthcare. |
| 4 | nit | `users/user.service.ts:57` | `const { password: _, ...result }` — variável `_` sinalizada pelo lint (no-unused-vars). Convenção: prefixo `_` já é ignorado na config; sem ação. |

## Como rodaria no fluxo

- **Local (pré-PR):** skill `review-pr` no diff antes de subir → o autor já corrige o óbvio.
- **No PR:** CodeRabbit/Copilot (ou `claude` headless) comenta inline; áreas clínica/auth/
  schema disparam **revisão humana obrigatória** (skill `review-clinical-change`).
