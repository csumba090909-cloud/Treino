# REP MODE 2.0

Aplicativo de treino, hidratação e evolução preparado para GitHub Pages, PWA e telas mobile.

## Publicação
O workflow `.github/workflows/pages.yml` publica automaticamente a versão atual do aplicativo quando houver push na branch `main`. Em **Settings → Pages**, selecione **GitHub Actions** em *Build and deployment*.

URL esperada: https://csumba090909-cloud.github.io/Treino/

## Mobile e PWA
Interface responsiva para celulares estreitos (320 px ou mais), tablets e desktop. O projeto usa caminhos relativos para funcionar sob `/Treino/`; inclui manifest, ícones e Service Worker. O modo offline fica disponível após o primeiro carregamento online em navegadores compatíveis.

## Estrutura e dependências
O workflow extrai os arquivos estáticos de um pacote versionado em `.github/rep-mode-assets/` e publica o conteúdo da pasta `public/`. Não exige servidor, Node ou Python no dispositivo do usuário.

## Dados
Os registros ficam no armazenamento local de cada navegador e não são sincronizados automaticamente entre aparelhos. Use o recurso de backup JSON para transferir ou guardar seus dados.