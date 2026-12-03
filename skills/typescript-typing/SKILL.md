# Tipagem TypeScript na Company

## Quando usar

Use em páginas, server functions, schemas, integrações, testes e tipos compartilhados.

## Diretrizes

- O `tsconfig.json` usa `strict`, `noUnusedLocals`, `noUnusedParameters` e `noUncheckedSideEffectImports`. Preserve essas verificações; não assuma flags que não estão configuradas.
- Reutilize os tipos e schemas existentes em `src/`. Dados de API, formulário, query string, cookies e variáveis de ambiente devem ser validados com Zod na fronteira antes de serem usados.
- Derive tipos de schemas quando a validação e o tipo descrevem o mesmo contrato. Evite manter interfaces duplicadas que divergem do schema.
- Prefira `unknown` para valores sem formato conhecido, faça narrowing com schema/guards e trate resultados ausentes explicitamente. Evite `any`, assertions não verificadas, non-null assertions e supressões de diagnóstico.
- Preserve diferenças entre browser e servidor. Não importe módulos de servidor, tipos de segredo ou clientes privados em código que possa entrar no bundle do navegador.
- Use tipos estreitos nos resultados e erros. Estados de carregamento, vazio, sucesso e erro devem ser representados sem combinações impossíveis de flags.

## Verificação

Rode `pnpm run typecheck` e `pnpm run lint`; o typecheck regenera rotas e mensagens Paraglide antes de executar `tsc --noEmit`.
