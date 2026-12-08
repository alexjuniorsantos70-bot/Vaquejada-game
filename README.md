# Vaquejada Arcade

![Prévia do jogo](preview.png)

Base de jogo 2D de vaquejada feita em HTML5 Canvas, sem bibliotecas e sem etapa de build. Você controla um vaqueiro que precisa encostar o boi dentro da faixa antes que ele escape do corredor. A dupla de apoio acompanha o boi e ajuda na pressão.

O objetivo desta versão é ser uma **base jogável e fácil de continuar**: todo o código está em um único arquivo `index.html`, comentado e organizado por blocos, para que a próxima sessão de trabalho (com a próxima leva de créditos) possa evoluir o jogo sem refazer nada.

## Como jogar

| Ação | Teclado | Celular |
| --- | --- | --- |
| Mover o vaqueiro | Setas ou WASD | Arrastar o dedo na tela |
| Encostar/pressionar o boi | Segurar `Espaço` | Tocar no botão **Puxar** (fica ligado/desligado) |
| Pausar | `P` ou `Esc` | — |
| Começar/reiniciar | `Espaço` | Tocar na tela |

Regras atuais:

- O boi entra pela direita e corre para a esquerda.
- Fique perto dele (círculo de encosto) e segure o encosto para empurrá-lo para baixo, até a faixa branca.
- A barra no topo mostra o progresso do encosto; ela só vale dentro da zona marcada entre as duas linhas douradas.
- Boi na faixa vale 100 pontos + 20 por rodada; cada acerto acelera o próximo boi.
- Se o boi sair pela esquerda, você perde uma das três vidas.
- O recorde fica salvo no navegador (localStorage, chave `vaquejada.best`).

## Rodar localmente

Não precisa de Node nem de servidor. Basta abrir o arquivo:

```bash
# opção 1: abrir direto
xdg-open index.html   # Linux
open index.html       # macOS
start index.html      # Windows

# opção 2: servir via HTTP (útil para testar no celular na mesma rede)
python3 -m http.server 8080
# depois acesse http://SEU-IP:8080
```

O jogo funciona offline, depois do primeiro carregamento.

## Publicar no GitHub (e jogar no celular)

```bash
cd vaquejada-game
git init -b main
git add .
git commit -m "Base jogável do Vaquejada Arcade"
git remote add origin https://github.com/SEU-USUARIO/vaquejada-game.git
git push -u origin main
```

Depois de enviar:

1. Abra o repositório no GitHub e vá em **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Salve e aguarde o link `https://SEU-USUARIO.github.io/vaquejada-game/`.

O repositório deste projeto tem `index.html` na raiz, portanto o Pages pode servir o jogo diretamente. O plano para continuar está em `ROADMAP.md`.

## Estrutura

```
vaquejada-game/
├── index.html          # jogo completo (HTML + CSS + JS)
├── README.md
├── LICENSE             # MIT
├── .gitignore
├── ROADMAP.md          # plano de continuação para as próximas sessões
└── preview.png         # captura da jogabilidade
```

Dentro do `index.html`, os blocos estão na ordem: utilidades → áudio → torcida → estado → input → update (regras) → draw (cenário, cavalo, boi, HUD) → loop.

## Ajustes rápidos (sem quebrar nada)

Os valores que mais mudam a sensação do jogo ficam no topo do script:

- `FAIXA_TOP` / `FAIXA_BOTTOM`: altura da faixa branca.
- `ZONE_X1` / `ZONE_X2`: trecho do corredor em que o encosto vale pontos.
- `spawnBoi()`: velocidade inicial (`72 + round * 8`) e posição do boi.
- `update()`: velocidade do vaqueiro (`const speed = 250`), alcance do encosto (`dist < 122`) e força do encosto (`boi.y += 86 * dt`).
- `state.pressProgress >= 1`: tempo necessário de encosto (0,55 s por padrão).

## Próximos passos

O plano detalhado está em [`ROADMAP.md`](ROADMAP.md). Em resumo: sprites de verdade, mais tipos de boi, obstáculos na pista, placar online e som ambiente.

## Licença

MIT — veja [LICENSE](LICENSE).
