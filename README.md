# Arena Pro — Chaveamento & Placar (PWA)

O Arena Pro está preparado como **Progressive Web App (PWA)**: pode ser instalado como aplicativo em Android, iPhone/iPad e computadores compatíveis, sem precisar publicar na Play Store ou App Store.

## Arquivos
- `index.html` — aplicativo completo.
- `manifest.json` — nome, aparência, tela independente e ícones PWA.
- `sw.js` — cache dos arquivos principais para abrir offline após o primeiro acesso.
- `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` — ícones do Arena Pro.

## Publicar no GitHub Pages
1. Extraia o ZIP.
2. Envie **todos os arquivos juntos** para a raiz do repositório GitHub, substituindo os arquivos antigos.
3. No GitHub, entre em **Settings → Pages**.
4. Selecione a branch `main` e a pasta `/ (root)` e salve.
5. Aguarde a publicação e abra o endereço `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

A instalação exige endereço seguro HTTPS (GitHub Pages já fornece HTTPS). Não abra o `index.html` diretamente como arquivo local para instalar.

## Instalar
- **Android:** abra o link no Chrome. Toque em **Instalar App** ou no menu ⋮ → **Instalar app** / **Adicionar à tela inicial**.
- **iPhone/iPad:** abra o link no **Safari** → **Compartilhar** → **Adicionar à Tela de Início** → **Adicionar**. O botão do app mostra essas instruções porque o Safari não oferece o mesmo botão automático do Android.
- **Windows (PC/notebook):** abra no Chrome ou Edge → clique em **Instalar App** ou no ícone de instalação na barra de endereço. Também pode usar o menu do navegador → **Aplicativos** → **Instalar este site como aplicativo**.
- **macOS e outros sistemas:** use um navegador compatível com instalação de PWA; se não houver opção de instalação, o app continua utilizável pelo navegador.

## Dados e funcionamento offline
Os eventos, atletas, chaves e placares ficam salvos no armazenamento local do navegador/aparelho. Cada aparelho mantém seus próprios dados: a instalação em outro aparelho **não transfere nem sincroniza automaticamente** os eventos. Abra o app online pelo menos uma vez para baixar os arquivos; depois, a interface principal pode abrir offline. Recursos que dependam de internet continuarão indisponíveis sem conexão.

**Importante:** antes de substituir a versão publicada, faça uma cópia de segurança dos dados. Limpar os dados do navegador ou desinstalar o app pode apagar informações armazenadas localmente.


Atualização: Natação e Atletismo agora usam classificação por tempo, sem mata-mata. Todos os inscritos da fase competem; o organizador define quantos avançam. Os tempos podem ser iniciados/parados individualmente ou todos juntos, e a próxima fase recebe os classificados com cronômetros zerados.
