# Traduções Paraglide na Company

## Quando usar

Use sempre que adicionar ou alterar texto visível ao usuário, nomes acessíveis, mensagens de validação ou conteúdo localizado.

## Diretrizes

- Mantenha `messages/{de,en,es,fr,it,pt,ru}.json` sincronizados nos sete idiomas, com a ordenação e o formato existentes.
- Use as funções geradas pelo Paraglide em vez de strings traduzíveis embutidas no JSX ou em respostas genéricas do servidor.
- Preserve placeholders e parâmetros com o mesmo significado em todos os idiomas. Mensagens de validação devem descrever o erro sem revelar dados internos.
- Verifique o uso real da chave em todos os fluxos relevantes; não deixe mensagens antigas ou duplicadas após substituir um texto.
- Não edite manualmente saída gerada de `src/paraglide/`; edite as fontes de mensagens e regenere-as pelo comando do projeto.

## Verificação

Rode `pnpm run typecheck`, que compila Paraglide, e `pnpm run check` para validar a formatação.
