# Plano de continuação

Este arquivo existe para que a próxima sessão (ou outra pessoa) saiba exatamente onde o projeto parou e o que fazer em seguida. Atualize o quadro de status a cada sessão.

## Estado atual (v0.1 — base jogável)

- [x] Cenário 2D de fim de tarde: céu, torcida, bandeirinhas, cerca e pista de terra.
- [x] Boi correndo pela pista com zigue-zague suave.
- [x] Vaqueiro controlável por teclado e por toque (arrastar).
- [x] Dupla de apoio que acompanha o boi e ajuda na pressão.
- [x] Mecânica de encosto com barra de progresso.
- [x] Faixa branca com zona de pontuação marcada.
- [x] Pontuação, rodadas progressivas, três vidas e recorde salvo no navegador.
- [x] Efeitos: poeira, tremor de tela, flash e sons sintetizados.
- [x] HUD, telas de início, pausa e fim de jogo.

## Próxima sessão — prioridade 1 (visual e leitura do jogo)

1. Substituir as formas geométricas por sprites desenhados à mão ou gerados por IA (cavalo em 6 quadros de galope, boi em 4 quadros, vaqueiro). Manter o mesmo ponto de origem usado hoje (`drawHorse` e `drawBoi`) para não mexer na lógica.
2. Criar um arquivo `assets/` e um carregador simples com `Promise.all` de `Image`, mantendo um fallback para as formas atuais enquanto as imagens não carregam.
3. Adicionar indicador de direção do boi (seta piscando quando ele está longe da faixa) para ensinar a mecânica sem texto.

## Prioridade 2 (profundidade de jogo)

4. Tipos de boi: manso (lento e fácil), arisco (muda de direção rápido) e "boi de cerca" (precisa de dois encostos seguidos). Sortear por rodada.
5. Obstáculos na pista: buraco, capim alto que reduz a velocidade do vaqueiro e poça que aumenta a derrapagem.
6. Modo dupla local: segundo jogador no mesmo teclado (setas + WASD) ou dois toques na tela.
7. Progressão: missões curtas por "vaquejada" (5 bois), bônus por acerto perfeito e desbloqueio de chapéus.

## Prioridade 3 (polimento e distribuição)

8. Música ambiente e efeitos gravados, com controle de volume e botão de mudo.
9. Placar online simples (por exemplo, Supabase ou Firebase) mantendo o recorde local como fallback offline.
10. Transformar em PWA (manifest + service worker) para instalar no Android e jogar sem internet.
11. Exportar também para desktop com Electron ou para Android com Capacitor, reaproveitando o mesmo `index.html`.

## Ideias guardadas (não fazer agora)

- Modo "corredor infinito" com o vaqueiro desviando de obstáculos.
- Personalização da dupla e da indumentária.
- Narração em áudio no momento do encosto.
- Replay curto do último acerto.

## Como retomar

1. Abrir `index.html` e conferir que a versão v0.1 roda.
2. Escolher um item da prioridade 1 e implementá-lo por partes pequenas.
3. Fazer `git commit` ao fim de cada parte, com mensagem curta do tipo `feat: sprites do boi`.
4. Marcar o item como concluído neste arquivo e anotar o que ficou pendente.

## Registro de sessões

| Data | Sessão | O que foi feito | Próximo passo |
| --- | --- | --- | --- |
| 2026-12-08 | v0.1 | Base jogável completa em um arquivo, estrutura de repositório e README | Sprites do cavalo e do boi |
