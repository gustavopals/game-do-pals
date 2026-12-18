# CLAUDE.md

Monorepo npm workspaces (`shared`, `server`, `client`). O servidor é autoritativo e o cliente só renderiza o estado.

## Comandos

- `npm install` na raiz.
- `npm run dev` sobe servidor e cliente juntos. Separados: `npm run dev:backend` (ws://localhost:3000) e
  `npm run dev:frontend` (http://localhost:5173).
- `DIFFICULTY=easy|normal|hard npm run dev:backend` escolhe o preset do servidor; `VITE_WS_URL` aponta o cliente
  para outro servidor.
- `npm run typecheck` e `npm run build` rodam em todos os workspaces.

O projeto não tem testes automatizados, então `typecheck` e `build` são a única verificação. Rode os dois antes de
concluir.

## Onde mora cada coisa

- Toda a lógica de jogo roda no servidor (`packages/server`). O cliente não tem regra de jogo; não a duplique nele.
- O contrato entre os dois é `packages/shared/src/types.ts` (`ClientMessage` e `ServerMessage`). Mudou a mensagem,
  mude lá primeiro.
- `packages/client/src/game/GameScene.ts` tem cerca de 3,5 mil linhas e é o cliente inteiro (telas, render, input).
- As texturas das entidades são geradas em runtime (`pixelArtCatalog.ts`), sem arquivos de imagem.
