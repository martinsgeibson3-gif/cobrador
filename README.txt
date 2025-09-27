INSTRUÇÕES RÁPIDAS — DebtCollector (CobradorApp)

1) Descompacte o arquivo zip em uma pasta.

2) Para testar localmente (recomendado):
   - Opção A (fácil, com Python):
     Abra um terminal na pasta e execute:
       python3 -m http.server 8000
     Depois abra no Chrome: http://localhost:8000
   - Opção B (Node.js):
     Se tiver Node instalado:
       npx http-server -c-1
     Depois abra o endereço mostrado pelo http-server.
   - Opção C (VSCode):
     Use a extensão "Live Server" e clique em "Go Live".

3) INSTALAR NA TELA INICIAL DO CELULAR:
   - No Chrome (Android): abra o site via http:// (ou no servidor), abra o menu (três pontos) e selecione "Adicionar à tela inicial".
   - No Safari (iPhone): abra via https:// e use "Compartilhar → Adicionar à Tela de Início".
   Observação: o navegador só oferecerá essa ação se o app estiver servido por HTTP(s) e o manifest / service worker estiverem acessíveis.

4) OFFLINE E PDF:
   - O service worker faz cache dos arquivos principais na primeira visita. Para garantir que tudo funcione offline (incluindo geração de PDF com jsPDF), abra o app UMA VEZ enquanto estiver online para permitir cache do recurso jsPDF (que é carregado via CDN).
   - Se quiser 100% offline sem depender do CDN, me peça que eu inclua o arquivo jsPDF localmente (eu já posso gerar isso e atualizar o zip).

5) HOSPEDAGEM (opcional):
   - GitHub Pages: crie um repositório, envie os arquivos descompactados e ative GitHub Pages nas configurações (branch main / root). O site ficará disponível em https://<seu-usuario>.github.io/<repo>.
   - Netlify: arraste a pasta para Netlify Drop ou conecte o repositório.
   - Ambos servem via HTTPS automaticamente, e a instalação na tela inicial funcionará melhor.

6) TROUBLESHOOT:
   - Se a opção "Adicionar à tela inicial" não aparecer, verifique:
     • Está servindo por HTTP/HTTPS (não somente abrindo o arquivo .html localmente sem servidor)?
     • O service worker foi registrado? (abra DevTools → Application → Service Workers).
     • O manifest está acessível (Network → manifest.json).

7) PRECISA DE AJUSTES?
   - Se quiser, eu já posso incluir o jsPDF local, mudar o ícone (cores), ou gerar uma versão com logo personalizado.

Obrigado — qualquer dúvida me fala que eu te guio passo-a-passo durante a instalação no seu celular.
