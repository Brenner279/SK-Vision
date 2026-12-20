# SK Vision — Realidade Mista Web

Uma implementação independente de realidade mista no navegador, desenvolvida para o repositório **Brenner279/SK-Vision**.

## Funcionalidades

- Câmera frontal ou traseira com visualização em tempo real.
- Rastreamento de até duas mãos com MediaPipe.
- Desenho do esqueleto da mão e cursor na ponta do indicador.
- Seleção por gesto de pinça (polegar + indicador).
- Arraste de painéis virtuais pelo cabeçalho usando pinça.
- Tela flutuante para vídeos do YouTube.
- Bloco de notas com gravação local no navegador.
- Objeto 3D demonstrativo em CSS 3D.
- Desenho no ar e controles por toque.

## Publicar no GitHub Pages

1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. O workflow `.github/workflows/deploy-pages.yml` publica o site automaticamente a cada atualização da branch `main`.
4. Acompanhe o processo na aba **Actions**.

Endereço esperado depois de uma publicação concluída:

https://brenner279.github.io/SK-Vision/

## Testar no Android

1. Abra o endereço publicado no Chrome.
2. Toque em **Iniciar experiência** e autorize a câmera.
3. Use boa iluminação e mantenha a mão visível diante da câmera.
4. Junte o polegar e o indicador para selecionar um botão.
5. Para mover um painel, mantenha a pinça sobre o cabeçalho e mova a mão.

Os botões também podem ser usados diretamente pelo toque na tela.

## Requisitos e observações

- É necessário HTTPS (o GitHub Pages fornece HTTPS) ou localhost para acessar a câmera.
- É necessária conexão com a internet no primeiro carregamento do reconhecimento de mãos. A biblioteca MediaPipe e o modelo são carregados de serviços externos.
- Vídeos do YouTube dependem de conexão e das permissões de incorporação definidas pelo proprietário do vídeo.
- Esta versão usa câmera passthrough com elementos sobrepostos à tela. Ainda não é um sistema ARCore com ancoragem espacial persistente no ambiente.
- O desempenho depende do aparelho, navegador, iluminação e temperatura do dispositivo.

## Estrutura

- `index.html`: aplicação completa (HTML, CSS e JavaScript).
- `manifest.webmanifest`: metadados para instalação como aplicativo web.
- `icon.svg`: ícone vetorial.
- `.github/workflows/deploy-pages.yml`: publicação automática no GitHub Pages.

## Tecnologias

- JavaScript ES Modules
- MediaPipe Tasks Vision / Hand Landmarker
- CSS 3D
- Web APIs: getUserMedia, localStorage e requestAnimationFrame

## Licença

O repositório mantém o arquivo de licença existente. Esta implementação foi escrita de forma independente; a biblioteca MediaPipe e os serviços externos permanecem sujeitos às suas próprias licenças e termos.
