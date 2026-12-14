# Blocos 3D

Jogo de blocos 3D para celular, instalável como app, com multiplayer entre amigos.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório novo (por exemplo `blocos3d`), público.
2. Envie todos os arquivos desta pasta para a raiz do repositório (botão **Add file > Upload files**).
3. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o jogo estará em `https://SEU-USUARIO.github.io/blocos3d/`.

## Instalar como app

- **Android (Chrome):** menu ⋮ > **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** botão Compartilhar > **Adicionar à Tela de Início**.

Depois de aberto uma vez, o jogo funciona offline (menos o multiplayer).

## Jogar com amigos

1. Uma pessoa toca em **Criar mundo** (com ou sem seed). Ela é o **anfitrião**.
2. O código do mundo aparece no topo (por exemplo `OURO42.K7P2`). Toque nele para ver de novo.
3. Os amigos abrem o app, digitam o código em **Entrar com código** e caem no mesmo mundo.

Detalhes importantes:

- O anfitrião precisa manter o jogo aberto. Se ele sair, os amigos continuam sozinhos no mundo que já carregaram.
- O mundo do anfitrião é salvo no aparelho dele. Para continuar depois, ele toca em **Continuar** no menu, e o código continua o mesmo.
- A conexão é direta entre os aparelhos (WebRTC, via PeerJS). Funciona bem no mesmo Wi-Fi e na maioria das redes. Algumas redes móveis ou corporativas bloqueiam esse tipo de conexão. Se não conectar, tente outro Wi-Fi ou outro anfitrião.
- A página pública do PeerJS (`0.peerjs.com`) só ajuda a apresentar os aparelhos uns aos outros. Os blocos e posições não passam por ela.

## Inventário e soltar itens

- **🎒** abre o inventário: toque num item para selecioná-lo e depois numa casa da barra para colocá-lo lá. Ali também ficam os botões **Soltar 1** e **Soltar tudo**.
- **📤** solta o item que está na mão: um toque solta 1, segurar solta a pilha toda. No teclado: `G` (1) ou `Shift+G` (pilha), e `I` abre o inventário.
- Itens soltos ficam no mundo, e qualquer jogador pode pegá-los chegando perto (no multiplayer todos veem). Quem solta só consegue pegar de volta depois de 1 segundo.

## O End

- Cada mundo tem um **Portal do End** escondido numa sala **subterrânea**, a uns 22 a 28 blocos do ponto de partida (a posição depende da seed). Não há bússola: procure uma escada de pedregulho descendo pelo chão, ou cave. A sala fica perto da camada das rochas mais profundas.
- Pise no quadrado roxo do portal para ir ao End: uma ilha de Pedra do End flutuando no vazio, com pilares de Obsidiana e um portal de volta no centro.
- Para voltar, pise no portal do End ou caia no vazio.
- A **Obsidiana** só quebra com picareta de diamante. O Portal do End não quebra.
- Cada dimensão tem seus próprios blocos e itens soltos. No multiplayer você só vê os amigos que estão na mesma dimensão.

## Animais, fome, Dragão do Fim e portal

- **Animais:** porcos, vacas e galinhas andam pelo mundo normal. Segure ⛏ mirando neles para atacar (espadas causam mais dano; dá para craftar espadas na mesa). Eles soltam **Carne crua**.
- **Fome:** o canto superior direito mostra ❤, 🍖 e 🛡. A fome cai com o tempo (mais rápido andando). Com a barra cheia a vida regenera mais rápido, e com fome zerada você perde vida aos poucos. Para comer, segure o alimento e toque em 🧱, ou use **Comer** no 🎒. Carne crua + carvão = **Carne assada** (craft sem mesa), que enche mais a fome.
- **Portal do End:** começa **inativo**. Mire nele e toque em 🧱 com **9 diamantes e 3 flores** no inventário para ativá-lo. As flores (vermelhas e amarelas) crescem na grama do mundo normal.
- **Dragão do Fim:** vive no End e voa em círculos sobre a ilha, mergulhando em quem está lá. Ataque com ⛏ (100 de vida, a barra aparece no topo). Ao ser derrotado solta Fragmentos do End, diamantes e obsidiana. No multiplayer a vida do dragão é compartilhada, e o anfitrião guarda se ele já foi derrotado.
- **Texturas:** itens, ferramentas e armaduras agora têm ícones pixelados no inventário, na barra, no baú e na lista de criação.

## Baú, minérios do End e armadura

- **Baú:** craftado com 8 tábuas. Mire nele e toque em 🧱 para abrir. Escolha um item e use **Mover 1** ou **Mover tudo** para guardar ou pegar. O conteúdo é compartilhado no multiplayer e o anfitrião o salva. Ao quebrar um baú, tudo o que estava dentro cai no chão. Mirando na Mesa de trabalho, o 🧱 também a abre.
- **End:** a ilha agora tem 6 baús com tesouros (diamantes, ferro, armaduras) e dois minérios novos dentro da Pedra do End: **Minério do End** (dá Fragmento do End) e **Diamante do End**. Os dois exigem picareta de ferro ou melhor.
- **Armadura:** capacete, peitoral, calça e botas de ferro, diamante e do End (o mais forte), todos craftados na mesa. No 🎒, selecione a peça e toque em **Equipar**. Para tirar, toque na peça na linha de armadura.
- **Vida:** o canto superior direito mostra ❤ e 🛡. Quedas de mais de 3 blocos causam dano, e a armadura reduz esse dano. A vida regenera sozinha.

## Animais, fome e Dragão do Fim

- **Animais:** porcos, vacas e galinhas andam pelo mundo normal. Segure ⛏ mirando neles para atacar. Eles fogem e soltam **Carne crua**. Espadas (de madeira a diamante) causam mais dano.
- **Fome:** o canto superior direito mostra ❤, 🍖 e 🛡. A fome cai com o tempo (mais rápido andando). Com fome alta a vida regenera mais rápido, e com fome zero você perde vida aos poucos. Para comer, segure a comida e toque em 🧱, ou use **Comer** no 🎒. Carne assada (carne crua + carvão, no menu de criação) recupera mais.
- **Ativar o Portal do End:** o portal agora começa **inativo**. Mire nele e toque em 🧱 com **9 diamantes** e **3 flores** no inventário. As flores (vermelhas e amarelas) crescem na grama do mundo normal.
- **Dragão do Fim:** vive no End. Ele circula a ilha e mergulha em quem estiver lá, causando dano. A barra de vida dele aparece no topo. Ao ser derrotado, solta Fragmentos do End, diamantes e obsidiana. No multiplayer o anfitrião controla o dragão e os animais.
- **Ícones:** os itens, ferramentas e armaduras do inventário agora têm textura em pixel art.

## Ver outros jogadores

Os amigos só aparecem quando há linha de visão até eles. Atrás de paredes ou debaixo da terra eles ficam invisíveis, então não dá para localizá-los através dos blocos.

## Inventário de quem entra no mundo de um amigo

O inventário de quem entra com um código fica salvo no próprio aparelho, separado por código de mundo. Ao sair e voltar, os itens continuam lá.

## Atualizar o jogo

Ao trocar arquivos no repositório, mude também `const V = 'blocos3d-v7'` em `sw.js` (por exemplo para `v2`), para os celulares baixarem a versão nova.

## Arquivos

- `index.html`: o jogo inteiro.
- `three.min.js` (three.js r128) e `peerjs.min.js` (PeerJS 1.5.4): bibliotecas, incluídas para funcionar offline.
- `manifest.webmanifest`, `sw.js` e `icon-*.png`: parte do app instalável.
