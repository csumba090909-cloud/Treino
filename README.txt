REP MODE 2.0 — pacote web local-first

ARQUIVOS
- index.html: ponto de entrada do aplicativo.
- styles.css / app.js: interface e lógica.
- manifest.webmanifest / sw.js: instalação PWA e cache offline.
- icon.svg / icon-192.png / icon-512.png: ícones do aplicativo.

COMO ABRIR
1) Extraia a pasta REP-MODE-2.0.
2) Para testar rapidamente em um computador com Python 3, abra um terminal dentro da pasta e execute:
   python -m http.server 8000
3) Acesse http://localhost:8000.
4) Para instalar como PWA em um celular, publique a pasta em uma hospedagem HTTPS ou sirva-a por localhost no dispositivo compatível. Service Workers não funcionam em file://.

DADOS E BACKUP
- Os dados são armazenados localmente no navegador, sob a chave repmode-v2.
- A primeira abertura tenta migrar os registros da versão anterior que estavam na chave repmode.
- Use Plano > Backup & portabilidade para exportar JSON ou CSV antes de limpar os dados do navegador.
- O backup JSON inclui perfil, configurações, sessões, hidratação, medidas e recordes.

OBSERVAÇÕES
- Não há dependências ou bibliotecas externas; o aplicativo funciona sem chamadas de API.
- O Service Worker faz cache do shell para uso offline após a primeira visita feita por HTTP/HTTPS.
- O esquema visual técnico dos exercícios é ilustrativo e simplificado; não substitui orientação presencial de execução.
