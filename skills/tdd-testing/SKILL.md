# TDD e testes da Company

## Quando usar

Use ao corrigir bugs, mudar comportamento de UI/API ou refatorar lógica observável.

## Fluxo

1. Defina o comportamento esperado e os cenários felizes, negativos e de borda.
2. Para bug, escreva um teste de regressão que falhe antes da correção. Para funcionalidade nova, cubra sucesso e falha relevante.
3. Confirme que o teste falha pela asserção esperada; implemente o mínimo e rode-o novamente.
4. Teste contratos e efeitos observáveis. Não enfraqueça assertions nem esconda erros reais por meio de mocks.
5. Refatore com os testes verdes e execute as verificações do escopo.

## Ferramentas e cenários

- Use Vitest e Testing Library conforme os testes existentes em `src/`.
- Mocke a rede no limite do cliente de Services; não presuma que a API remota está disponível em unit tests.
- Para UI, considere carregamento, vazio, erro, sucesso e viewport móvel quando aplicável.
- Preserve a tipagem dos testes. Rode `pnpm run typecheck`, `pnpm run test` e `pnpm run lint` nos arquivos/escopo apropriados.
- Use cobertura configurada no projeto quando pertinente; não declare uma porcentagem que não foi medida.
