# Arena Pro — Chaveamento & Placar Multi-Modalidade (PWA)

Aplicativo web instalável (PWA) com salvamento 100% local no próprio aparelho (`localStorage`).

## Arquivos incluídos
- `index.html` — Aplicativo completo (chaveamento, placar, cronômetros, impressão A4 e botão de instalação)
- `manifest.json` — Configuração de aplicativo instalável (Android, iPhone, PC e Notebook)
- `sw.js` — Service Worker para funcionamento offline após o primeiro carregamento
- `icon.svg` — Ícone do aplicativo

## Como publicar no GitHub Pages
1. Crie um repositório público no GitHub (ex.: `arena-pro`).
2. Envie todos os arquivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) para a raiz do repositório.
3. No repositório, acesse **Settings → Pages**.
4. Em **Source**, selecione **Deploy from a branch**, escolha `main` e pasta `/ (root)` e clique em **Save**.
5. O app ficará disponível em `https://SEU-USUARIO.github.io/arena-pro/`.

## Como instalar nos aparelhos
- **Android (Chrome):** Abra o link e toque em **📲 Instalar App** (ou no menu `⋮` → **Instalar app**).
- **iPhone (Safari):** Abra o link, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
- **PC / Notebook (Chrome ou Edge):** Abra o link e clique em **📲 Instalar App** no topo ou no ícone de instalação na barra de endereços.

## Salvamento dos eventos
Todos os eventos, modalidades, atletas, chaveamentos e placares são salvos automaticamente no armazenamento local (`localStorage`) do aparelho utilizado.
