# REP MODE 2.0

Aplicativo estático de treino, hidratação e evolução, pronto para GitHub Pages.

## Publicar no repositório `csumba090909-cloud/Treino`

1. Extraia este ZIP.
2. Abra a pasta `REP-MODE-2.0` e envie **todo o conteúdo dela** para a raiz do repositório, substituindo o `index.html` antigo. Não envie a pasta `REP-MODE-2.0` como uma subpasta.
3. No GitHub, entre em **Settings → Pages → Build and deployment** e selecione **GitHub Actions** como fonte.
4. O workflow incluído em `.github/workflows/pages.yml` fará o deploy quando os arquivos do site forem enviados para a branch `main`.

Endereço esperado: https://csumba090909-cloud.github.io/Treino/

## Compatibilidade

- Site 100% estático: não precisa de servidor, Node ou Python.
- Caminhos relativos (`./`) compatíveis com o subdiretório `/Treino/`.
- Layout responsivo para celular (incluindo telas estreitas), tablet e desktop.
- PWA com manifest e Service Worker; o cache offline é ativado depois do primeiro acesso online em navegador compatível.
- Sem bibliotecas ou chamadas de API externas.

## Dados

Os dados são armazenados no navegador (localStorage) e não são sincronizados automaticamente entre dispositivos. Exporte um backup JSON antes de limpar os dados do navegador ou trocar de aparelho.
