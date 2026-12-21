# REP MODE 2.0

Este repositório será a hospedagem do REP MODE 2.0. O pacote completo preparado para GitHub Pages está disponível no arquivo ZIP entregue nesta conversa.

## Como colocar a versão 2.0 no ar

1. Baixe e extraia `REP-MODE-2.0-GITHUB-PAGES.zip`.
2. Abra a pasta `REP-MODE-2.0` e envie **o conteúdo dela** para a raiz deste repositório, substituindo o `index.html` antigo e adicionando `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest` e `icon.svg`.
3. Em **Settings → Pages → Build and deployment**, escolha **GitHub Actions**.
4. O workflow `Deploy REP MODE to GitHub Pages` será executado ao detectar os arquivos do aplicativo na branch `main`.

URL esperada: https://csumba090909-cloud.github.io/Treino/

## Compatibilidade

O aplicativo é estático, não precisa de servidor, Node ou Python. Os recursos usam caminhos relativos para funcionar no subdiretório `/Treino/`. A interface é responsiva para celular, tablet e desktop; o manifest e o Service Worker habilitam instalação e cache offline em navegadores compatíveis.

## Dados e privacidade

Os registros ficam no armazenamento local do navegador. Eles não são sincronizados automaticamente entre dispositivos. Use a função de backup JSON para exportar ou transferir seus dados.