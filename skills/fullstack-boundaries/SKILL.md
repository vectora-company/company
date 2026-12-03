# Fronteiras server/browser e Services

## Quando usar

Use ao criar ou alterar server functions, autenticação, cookies, billing, chamadas ao Services ou dados privados.

## Diretrizes

- Código em `src/server/fns/` roda no servidor. Chamadas privadas devem passar pelo cliente central em `src/lib/services/client.ts`; não faça chamadas privilegiadas diretamente do browser.
- Segredos não podem aparecer em `VITE_*`, código de rota client-side, logs, erros expostos ao usuário ou bundles. Preserve a sessão em cookie HttpOnly e não exponha tokens de sessão ao JavaScript da página.
- Valide entrada e resposta de Services com os schemas existentes. Trate status, corpo malformado, timeout e falha de rede como resultados distintos; não converta erro em sucesso vazio.
- Confira autorização e propriedade da conta no lado servidor em cada operação. Uma rota escondida ou botão desabilitado não é controle de acesso.
- Mantenha erros públicos limitados e úteis; registre contexto seguro no servidor sem credenciais ou dados sensíveis.
- Não acople Company aos bancos ou detalhes internos do Services. Use o contrato HTTP suportado pelo cliente central.

## Verificação

Cubra sucesso e erro sem depender de API externa nos testes unitários. Rode `pnpm run typecheck`, `pnpm run test` nos arquivos alterados e `pnpm run lint`.
