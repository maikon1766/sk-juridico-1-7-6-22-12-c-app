# Plano do projeto: SK-Juridico-1-7-6-22-12-C

_Gerado pelo Mini SK em 22/12/2026, 20:11:57_

## Resumo

- Arquivos: **999** (28.8 MB)
- Tipo: projeto Node com 1 package.json
- Arquivos por tipo: JavaScript 570, HTML 112, TSX 94, PNG 50, TypeScript 40, Markdown 33, Python 21, JSON 17, CSS 14, Batch 11, SVG 9, Shell 9, Texto 8, ICO 2, ZIP 2, GITKEEP 2, YAML 1, Git 1, NPMRC 1, TOML 1, JPG 1
- Dependências diferentes: **123** (105 obrigatórias, 18 só para montar)
- Restos da Replit: **23 arquivo(s)**

## 📦 sk-juridico — `package.json`

- Arquivo principal: `electron/main.cjs`

**Comandos (scripts):**

| Comando | O que faz | Executa |
|---|---|---|
| `dev` | Liga o app em modo de teste (atualiza sozinho) | `node iniciar.mjs` |
| `tela` | — | `vite --host 0.0.0.0 --port 5173` |
| `servidor` | — | `node build-server.mjs && node --enable-source-maps dist/server/index.mjs` |
| `build` | Gera a versão final (pasta dist) | `vite build && node build-server.mjs` |
| `start` | Liga a versão final | `node --enable-source-maps dist/server/index.mjs` |
| `index` | — | `vite build --mode index` |
| `banco` | — | `drizzle-kit push --config drizzle.config.ts` |
| `verificar` | — | `tsc --noEmit -p tsconfig.json` |
| `programa` | — | `electron .` |
| `exe` | — | `npm run build && electron-builder --win nsis portable --x64 --publish never` |

**Dependências (o app precisa) — 105:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `@google/genai` | ^1.52.0 | IA Gemini | 🤖 IA |
| `@hookform/resolvers` | ^3.10.0 | Liga o formulário às regras do Zod | 🖥 Tela |
| `@radix-ui/react-accordion` | ^1.2.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-alert-dialog` | ^1.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-aspect-ratio` | ^1.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-avatar` | ^1.1.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-checkbox` | ^1.1.5 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-collapsible` | ^1.1.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-context-menu` | ^2.2.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-dialog` | ^1.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-dropdown-menu` | ^2.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-hover-card` | ^1.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-label` | ^2.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-menubar` | ^1.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-navigation-menu` | ^1.2.6 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-popover` | ^1.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-progress` | ^1.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-radio-group` | ^1.2.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-scroll-area` | ^1.2.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-select` | ^2.1.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-separator` | ^1.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-slider` | ^1.2.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-slot` | ^1.2.0 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-switch` | ^1.1.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-tabs` | ^1.1.4 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-toast` | ^1.2.7 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-toggle` | ^1.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-toggle-group` | ^1.1.3 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@radix-ui/react-tooltip` | ^1.2.0 | Peça de interface pronta (botão, menu, janela) usada pelo shadcn/ui | 🖥 Tela |
| `@tailwindcss/typography` | ^0.5.15 | Estilo bonito para textos longos | 🎨 Estilo |
| `@tailwindcss/vite` | ^4.1.14 | Liga o Tailwind no Vite | 🎨 Estilo |
| `@tanstack/react-query` | ^5.90.21 | Busca e guarda dados do servidor nas telas | 🖥 Tela |
| `@tiptap/extension-color` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-font-family` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-heading` | ^3.23.1 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-highlight` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-link` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-paragraph` | ^3.23.1 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-table` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-table-cell` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-table-header` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-table-row` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-text-align` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-text-style` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/extension-underline` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/pm` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/react` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@tiptap/starter-kit` | ^3.22.5 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `@types/connect-pg-simple` | ^7.0.3 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/express-session` | ^1.19.0 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/jsonwebtoken` | ^9.0.10 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/multer` | ^2.1.0 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/node` | ^25.3.3 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/react` | ^19.2.0 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/react-dom` | ^19.2.0 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@vitejs/plugin-react` | ^5.0.4 | Faz o Vite entender React | 🔧 Montagem |
| `adm-zip` | ^0.5.17 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `class-variance-authority` | ^0.7.1 | Variações de botões/estilos (shadcn/ui) | 🎨 Estilo |
| `clsx` | ^2.1.1 | Monta listas de classes CSS | 🎨 Estilo |
| `cmdk` | ^1.1.1 | Caixa de comandos/busca rápida | 🖥 Tela |
| `connect-pg-simple` | ^10.0.0 | Guarda as sessões de login no Postgres | 🗄 Servidor |
| `cookie-parser` | ^1.4.7 | Lê cookies (login) | 🗄 Servidor |
| `cors` | ^2 | Deixa a tela falar com o servidor de outro endereço | 🗄 Servidor |
| `date-fns` | ^3.6.0 | Datas (formatar, somar dias, prazos) | 🧰 Utilidade |
| `docx` | ^9.6.1 | Cria arquivos Word (.docx) | 🧰 Utilidade |
| `drizzle-orm` | ^0.45.2 | Conversa com o banco de dados (Postgres) | 🛢 Banco |
| `drizzle-zod` | ^0.8.3 | Gera as regras do Zod a partir do banco | 🛢 Banco |
| `embla-carousel-react` | ^8.6.0 | Carrossel de imagens/cartões | 🖥 Tela |
| `express` | ^5 | Servidor (recebe os pedidos das telas: salvar, IA, banco) | 🗄 Servidor |
| `express-rate-limit` | ^8.5.1 | Limita pedidos (proteção) | 🗄 Servidor |
| `express-session` | ^1.19.0 | Sessão de login | 🗄 Servidor |
| `framer-motion` | ^12.23.24 | Animações nas telas | 🖥 Tela |
| `html-entities` | ^2.6.0 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `input-otp` | ^1.4.2 | Campo de código (tipo SMS) | 🖥 Tela |
| `jsonwebtoken` | ^9.0.3 | Token de login (JWT) | 🗄 Servidor |
| `lucide-react` | ^0.545.0 | Ícones (desenhos dos botões) | 🖥 Tela |
| `mammoth` | ^1.12.0 | Lê arquivos Word (.docx) | 🧰 Utilidade |
| `memorystore` | ^1.6.8 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `multer` | ^2.1.1 | Recebe arquivos enviados (upload) | 🗄 Servidor |
| `next-themes` | ^0.4.6 | Tema claro/escuro | 🖥 Tela |
| `openai` | ^6.36.0 | IA da OpenAI (ChatGPT) — também serve p/ Groq, OpenRouter | 🤖 IA |
| `p-limit` | ^7.3.0 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `p-retry` | ^8.0.0 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `pdfjs-dist` | ^5.7.284 | Lê PDFs | 🧰 Utilidade |
| `pg` | ^8.20.0 | Conexão com Postgres | 🛢 Banco |
| `pino` | ^9 | Escreve o log do servidor | 🗄 Servidor |
| `pino-http` | ^10 | Log de cada pedido ao servidor | 🗄 Servidor |
| `react` | 19.1.0 | Biblioteca que monta as telas do app | 🖥 Tela |
| `react-day-picker` | ^9.11.1 | Calendário para escolher datas | 🖥 Tela |
| `react-dom` | 19.1.0 | Coloca as telas do React no navegador | 🖥 Tela |
| `react-hook-form` | ^7.55.0 | Formulários (campos, validação) | 🖥 Tela |
| `react-icons` | ^5.4.0 | Ícones | 🖥 Tela |
| `react-resizable-panels` | ^2.1.7 | Painéis que mudam de tamanho | 🖥 Tela |
| `recharts` | ^2.15.2 | Gráficos | 🖥 Tela |
| `sonner` | ^2.0.7 | Avisos que aparecem no canto da tela | 🖥 Tela |
| `tailwind-merge` | ^3.3.1 | Junta classes do Tailwind sem conflito | 🎨 Estilo |
| `tailwindcss` | ^4.1.14 | Estilos prontos por classes (cores, espaços, tamanhos) | 🎨 Estilo |
| `tesseract.js` | ^5.1.1 | Lê texto de imagens (OCR) | 🧰 Utilidade |
| `tw-animate-css` | ^1.4.0 | Animações prontas para Tailwind | 🎨 Estilo |
| `vaul` | ^1.1.2 | Gaveta que sobe de baixo (celular) | 🖥 Tela |
| `vite` | ^7.3.2 | Monta (builda) o app e roda o modo de teste rápido | 🔧 Montagem |
| `wouter` | ^3.9.0 | Troca de páginas dentro do app (rotas) — leve | 🖥 Tela |
| `zod` | ^3.25.76 | Confere se os dados estão no formato certo | 🧰 Utilidade |
| `msedge-tts` | >=1.3.4 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `ws` | ^8.18.0 | Conexão em tempo real (WebSocket) | 🗄 Servidor |

**Dependências de montagem (dev) — 18:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `@capacitor/android` | ^8.3.4 | Projeto Android do Capacitor | 📱 APK |
| `@capacitor/cli` | ^8.3.4 | Comandos do Capacitor (só para montar) | 📱 APK |
| `@capacitor/core` | ^8.3.4 | Transforma o app em APK (Android) | 📱 APK |
| `@types/cookie-parser` | ^1.4.10 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/cors` | ^2.8.19 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `@types/express` | ^5.0.6 | Tipos do Express (só para montar) | 📐 Tipos |
| `@types/pg` | ^8.18.0 | Tipos para o TypeScript — só para montar, pode ignorar | 📐 Tipos |
| `drizzle-kit` | ^0.31.9 | Cria/atualiza as tabelas do banco | 🛢 Banco |
| `esbuild` | ^0.27.3 | Empacotador rápido: junta o servidor num arquivo só | 🔧 Montagem |
| `esbuild-plugin-pino` | ^2.3.3 | Faz o esbuild funcionar com o Pino (log) | 🔧 Montagem |
| `pino-pretty` | ^13 | Deixa o log legível | 🗄 Servidor |
| `prettier` | ^3.8.1 | Arruma a formatação do código | 🧪 Teste |
| `thread-stream` | 3.1.0 | (sem descrição — toque no nome para ver no npm) | ❔ |
| `tsx` | ^4.21.0 | Roda arquivos TypeScript direto (servidor em modo teste) | 🔧 Montagem |
| `typescript` | ~5.9.2 | JavaScript com tipos — só para montar, não vai pro app final | 🔧 Montagem |
| `vite-plugin-singlefile` | ^2.3.0 | Plugin do Vite (montagem) | 🔧 Montagem |
| `electron` | 33.2.1 | Executável de computador (janela própria) | 💻 EXE |
| `electron-builder` | 25.1.8 | Gera o .exe do Electron | 💻 EXE |

## ⛔ Restos da Replit (tirar ou trocar)

- client/public/ferramentas/cacabug/ferramentas/analisador-universal.js — 12 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/catalogador.js — 1 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/cirurgiao.js — 10 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/comparador-versoes.js — 1 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/oficina-v4.js — 1 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/preparador.js — 8 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/projeto-lab.js — 4 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/raiox-pacotes.js — 1 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js — 15 menção(ões)
- client/public/ferramentas/cacabug/ferramentas/um-por-um.js — 1 menção(ões)
- client/public/ferramentas/cacabug/js/60-comparar.js — 3 menção(ões)
- client/public/ferramentas/cacabug/js/lib/plano-core.js — 2 menção(ões)
- client/public/ferramentas/comparador.html — 1 menção(ões)
- client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html — 1 menção(ões)
- client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html — 8 menção(ões)
- client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html — 4 menção(ões)
- client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/95-fatiador.js — 1 menção(ões)
- client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html — 1 menção(ões)
- client/public/ferramentas/mini-sk/js/96c-preparar.js — 2 menção(ões)
- client/public/ferramentas/mini-sk/js/97-analise.js — 6 menção(ões)
- client/public/ferramentas/mini-sk/js/lib/plano-core.js — 2 menção(ões)
- PLANO.md — 5 menção(ões)
- RECEITA.md — 1 menção(ões)

## Arquivos importantes (42) — mandar estes para a IA

- `.github/workflows/juridico.yml`
- `capacitor.config.ts`
- `client/manifest.json`
- `client/public/ferramentas/cacabug/ferramentas/meu-chat/manifest.json`
- `client/public/ferramentas/cacabug/manifest.json`
- `client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/manifest.json`
- `client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/manifest.json`
- `client/public/ferramentas/meu-chat/manifest.json`
- `client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/manifest.json`
- `client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/manifest.json`
- `client/public/ferramentas/mini-juridico/manifest.json`
- `client/public/ferramentas/mini-juridico/netlify.toml`
- `client/public/ferramentas/mini-sk/manifest.json`
- `client/public/manifest.json`
- `client/src/App.tsx`
- `client/src/main.tsx`
- `drizzle.config.ts`
- `electron/main.cjs`
- `electron/preload.cjs`
- `manifest.json`
- `package.json`
- `server/index.ts`
- `server/routes/ai.ts`
- `server/routes/assinatura.ts`
- `server/routes/auth-jwt.ts`
- `server/routes/colaborativo.ts`
- `server/routes/compat.ts`
- `server/routes/crud.ts`
- `server/routes/drive-sync.ts`
- `server/routes/extra.ts`
- `server/routes/health.ts`
- `server/routes/index.ts`
- `server/routes/integracoes.ts`
- `server/routes/jurisprudencia.ts`
- `server/routes/ollama.ts`
- `server/routes/pje.ts`
- `server/routes/prazos.ts`
- `server/routes/settings.ts`
- `server/routes/status.ts`
- `server/routes/upload.ts`
- `tsconfig.json`
- `vite.config.ts`

## Estrutura completa (999 arquivos)

```
├── .github/
│   └── workflows/
│       └── juridico.yml
├── .sk/
│   └── hub.json
├── client/
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── icon-128.png
│   │   ├── icon-144.png
│   │   ├── icon-152.png
│   │   ├── icon-16.png
│   │   ├── icon-180.png
│   │   ├── icon-192.png
│   │   ├── icon-32.png
│   │   ├── icon-384.png
│   │   ├── icon-48.png
│   │   ├── icon-512.png
│   │   ├── icon-72.png
│   │   ├── icon-96.png
│   │   ├── icon.svg
│   │   ├── maskable-192.png
│   │   ├── maskable-512.png
│   │   └── maskable.svg
│   ├── public/
│   │   ├── ferramentas/
│   │   │   ├── ai-studio/
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── ais-tudo.js
│   │   │   │   │   ├── baixar-seguro.js
│   │   │   │   │   ├── celular-firme.js
│   │   │   │   │   ├── conversa-celular.js
│   │   │   │   │   ├── economico.js
│   │   │   │   │   ├── editor-projeto.js
│   │   │   │   │   ├── ferramentas-extras.js
│   │   │   │   │   ├── github-projeto.js
│   │   │   │   │   ├── juridico-motor.js
│   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   ├── md-vivo.js
│   │   │   │   │   ├── modo-juridico.js
│   │   │   │   │   ├── montar-app.js
│   │   │   │   │   ├── pacotes.js
│   │   │   │   │   ├── partes-juntar.js
│   │   │   │   │   ├── pc-acoes.js
│   │   │   │   │   ├── pc-extras.js
│   │   │   │   │   ├── ponte-pai.js
│   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   ├── receitas.js
│   │   │   │   │   ├── repo-ais.js
│   │   │   │   │   ├── rodar-projeto.js
│   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   ├── tela-compacta.js
│   │   │   │   │   ├── terminal-chat.js
│   │   │   │   │   ├── terminal-claro.js
│   │   │   │   │   ├── voz-ais.js
│   │   │   │   │   ├── voz-conversa.js
│   │   │   │   │   └── zip-indice.js
│   │   │   │   ├── kits/
│   │   │   │   │   ├── juntar.py
│   │   │   │   │   ├── organizar.py
│   │   │   │   │   ├── servir.py
│   │   │   │   │   ├── verificar.bat
│   │   │   │   │   ├── verificar.sh
│   │   │   │   │   └── voz-francisco.py
│   │   │   │   ├── lib/
│   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   └── segredos.js
│   │   │   │   └── index.html
│   │   │   ├── cacabug/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── ai-studio/
│   │   │   │   │   │   ├── icons/
│   │   │   │   │   │   │   ├── icon-192.png
│   │   │   │   │   │   │   └── icon-512.png
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── ais-tudo.js
│   │   │   │   │   │   │   ├── baixar-seguro.js
│   │   │   │   │   │   │   ├── celular-firme.js
│   │   │   │   │   │   │   ├── conversa-celular.js
│   │   │   │   │   │   │   ├── economico.js
│   │   │   │   │   │   │   ├── editor-projeto.js
│   │   │   │   │   │   │   ├── ferramentas-extras.js
│   │   │   │   │   │   │   ├── github-projeto.js
│   │   │   │   │   │   │   ├── juridico-motor.js
│   │   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   │   ├── md-vivo.js
│   │   │   │   │   │   │   ├── modo-juridico.js
│   │   │   │   │   │   │   ├── pacotes.js
│   │   │   │   │   │   │   ├── partes-juntar.js
│   │   │   │   │   │   │   ├── pc-acoes.js
│   │   │   │   │   │   │   ├── pc-extras.js
│   │   │   │   │   │   │   ├── ponte-pai.js
│   │   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   │   ├── receitas.js
│   │   │   │   │   │   │   ├── repo-ais.js
│   │   │   │   │   │   │   ├── rodar-projeto.js
│   │   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   │   │   ├── tela-compacta.js
│   │   │   │   │   │   │   ├── terminal-chat.js
│   │   │   │   │   │   │   ├── terminal-claro.js
│   │   │   │   │   │   │   ├── voz-ais.js
│   │   │   │   │   │   │   ├── voz-conversa.js
│   │   │   │   │   │   │   └── zip-indice.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── juntar.py
│   │   │   │   │   │   │   ├── organizar.py
│   │   │   │   │   │   │   ├── servir.py
│   │   │   │   │   │   │   ├── verificar.bat
│   │   │   │   │   │   │   ├── verificar.sh
│   │   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   └── segredos.js
│   │   │   │   │   │   └── index.html
│   │   │   │   │   ├── meu-chat/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── app.css
│   │   │   │   │   │   ├── docs/
│   │   │   │   │   │   │   ├── cacabug.md
│   │   │   │   │   │   │   ├── laboratorio.md
│   │   │   │   │   │   │   ├── meuchat.md
│   │   │   │   │   │   │   ├── minisk.md
│   │   │   │   │   │   │   └── sk-juridico-html.md
│   │   │   │   │   │   ├── icons/
│   │   │   │   │   │   │   ├── icon-192.png
│   │   │   │   │   │   │   └── icon-512.png
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   │   │   ├── ferramentas-lista.js
│   │   │   │   │   │   │   │   ├── ferramentas-montadas.js
│   │   │   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   │   │   ├── guia-versoes.js
│   │   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   │   │   ├── 11-online.js
│   │   │   │   │   │   │   ├── 12-nuvem.js
│   │   │   │   │   │   │   ├── 13-aovivo.js
│   │   │   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   │   │   ├── 16-ver-nuvem.js
│   │   │   │   │   │   │   ├── 20-provedores.js
│   │   │   │   │   │   │   ├── 30-memoria.js
│   │   │   │   │   │   │   ├── 33-contextos.js
│   │   │   │   │   │   │   ├── 34-guia.js
│   │   │   │   │   │   │   ├── 35-jeito.js
│   │   │   │   │   │   │   ├── 36-gasto.js
│   │   │   │   │   │   │   ├── 37-arquivos.js
│   │   │   │   │   │   │   ├── 37-limpo.js
│   │   │   │   │   │   │   ├── 38-codigos.js
│   │   │   │   │   │   │   ├── 38-voz-conversa.js
│   │   │   │   │   │   │   ├── 39-qr.js
│   │   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   │   ├── 41-pronto.js
│   │   │   │   │   │   │   ├── 42-testar.js
│   │   │   │   │   │   │   ├── 43-links.js
│   │   │   │   │   │   │   ├── 44-docs.js
│   │   │   │   │   │   │   ├── 45-mesa.js
│   │   │   │   │   │   │   ├── 50-internet.js
│   │   │   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   │   │   ├── 70-texto.js
│   │   │   │   │   │   │   ├── 80-chat.js
│   │   │   │   │   │   │   ├── 85-config.js
│   │   │   │   │   │   │   ├── 87-cofre.js
│   │   │   │   │   │   │   ├── 88-repo-terminal.js
│   │   │   │   │   │   │   ├── 89-kits.js
│   │   │   │   │   │   │   ├── 90-backup.js
│   │   │   │   │   │   │   ├── 91-restaurar.js
│   │   │   │   │   │   │   ├── 95-ponte-lab.js
│   │   │   │   │   │   │   ├── 99-app.js
│   │   │   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   │   │   └── nuvem-embutida.js
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.txt
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   ├── README.md
│   │   │   │   │   │   ├── sw.js
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── analisador-corretor.js
│   │   │   │   │   ├── analisador-projeto.js
│   │   │   │   │   ├── analisador-universal.js
│   │   │   │   │   ├── banco-neon.js
│   │   │   │   │   ├── caca-sql.js
│   │   │   │   │   ├── catalogador.js
│   │   │   │   │   ├── chaves.js
│   │   │   │   │   ├── cirurgiao-juridico.js
│   │   │   │   │   ├── cirurgiao.js
│   │   │   │   │   ├── colecionador-receitas.js
│   │   │   │   │   ├── comparador-versoes.js
│   │   │   │   │   ├── corretor-auto.js
│   │   │   │   │   ├── dependencias.js
│   │   │   │   │   ├── desembrulhar.js
│   │   │   │   │   ├── destravar-html.js
│   │   │   │   │   ├── dissecador.js
│   │   │   │   │   ├── dividir-juntar.js
│   │   │   │   │   ├── gerador-eas.js
│   │   │   │   │   ├── imagem.js
│   │   │   │   │   ├── juntador-plus.js
│   │   │   │   │   ├── leitor-backup.js
│   │   │   │   │   ├── leitor-md.js
│   │   │   │   │   ├── leitor.js
│   │   │   │   │   ├── limpa-projeto.js
│   │   │   │   │   ├── mapa-rotas.js
│   │   │   │   │   ├── mapeador.js
│   │   │   │   │   ├── markdown.js
│   │   │   │   │   ├── monta-projeto.js
│   │   │   │   │   ├── montar.py
│   │   │   │   │   ├── oficina-v4.js
│   │   │   │   │   ├── ordem.txt
│   │   │   │   │   ├── playground.js
│   │   │   │   │   ├── preparador.js
│   │   │   │   │   ├── procurar.js
│   │   │   │   │   ├── projeto-lab.js
│   │   │   │   │   ├── pwa.js
│   │   │   │   │   ├── raio-x-pasta.js
│   │   │   │   │   ├── raiox-pacotes.js
│   │   │   │   │   ├── raiox-projetos.js
│   │   │   │   │   ├── raiox-zip.js
│   │   │   │   │   ├── raiox.js
│   │   │   │   │   ├── restaurador.js
│   │   │   │   │   ├── scanner-pro.js
│   │   │   │   │   ├── sem-chiclete.js
│   │   │   │   │   ├── triagem.js
│   │   │   │   │   ├── tsx-para-html.js
│   │   │   │   │   └── um-por-um.js
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── chat-eco.js
│   │   │   │   │   │   ├── chat-oficial.js
│   │   │   │   │   │   ├── expo-core.js
│   │   │   │   │   │   ├── kits-embutidos.js
│   │   │   │   │   │   ├── organizar-core.js
│   │   │   │   │   │   ├── plano-core.js
│   │   │   │   │   │   └── sk-repo.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 20-zip.js
│   │   │   │   │   ├── 30-projeto.js
│   │   │   │   │   ├── 40-ferramentas.js
│   │   │   │   │   ├── 45-organizar.js
│   │   │   │   │   ├── 46-limpo.js
│   │   │   │   │   ├── 47-abrir-github.js
│   │   │   │   │   ├── 48-repo.js
│   │   │   │   │   ├── 50-relatorios.js
│   │   │   │   │   ├── 60-comparar.js
│   │   │   │   │   ├── 70-ia.js
│   │   │   │   │   ├── 80-terminal.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── lib/
│   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   ├── diff-LICENSE.txt
│   │   │   │   │   ├── diff.min.js
│   │   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   └── pako.min.js
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   ├── README.md
│   │   │   │   └── sw.js
│   │   │   ├── laboratorio-sk/
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── estudio-historias/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   │   │   ├── 20-caso.js
│   │   │   │   │   │   │   ├── 30-roteiro.js
│   │   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   │   ├── 42-som.js
│   │   │   │   │   │   │   ├── 44-voz-ia.js
│   │   │   │   │   │   │   ├── 46-musica.js
│   │   │   │   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   │   │   │   ├── 50-imagens.js
│   │   │   │   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   │   │   │   ├── 60-video.js
│   │   │   │   │   │   │   ├── 70-config.js
│   │   │   │   │   │   │   ├── 75-arrumar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   │   │   └── faxina-termux.sh
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── instalar-voz-clonada.bat
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   ├── sw.js
│   │   │   │   │   │   ├── voz-clonada.py
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── laboratorio-projetos/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   ├── antigo.css
│   │   │   │   │   │   │   ├── app.css
│   │   │   │   │   │   │   └── extra.css
│   │   │   │   │   │   ├── ferramentas/
│   │   │   │   │   │   │   ├── laboratorio2/
│   │   │   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   │   │   ├── 00-casca.js
│   │   │   │   │   │   │   │   │   ├── 02-importar.js
│   │   │   │   │   │   │   │   │   ├── 03-dependencias.js
│   │   │   │   │   │   │   │   │   ├── 04-analisar.js
│   │   │   │   │   │   │   │   │   ├── 05-plano.js
│   │   │   │   │   │   │   │   │   ├── 05a-markdown.js
│   │   │   │   │   │   │   │   │   ├── 06-scripts.js
│   │   │   │   │   │   │   │   │   ├── 06b-scripts-fim.js
│   │   │   │   │   │   │   │   │   ├── 07-terminal.js
│   │   │   │   │   │   │   │   │   ├── 07a-busca-npm.js
│   │   │   │   │   │   │   │   │   ├── 08-exportar.js
│   │   │   │   │   │   │   │   │   ├── 09-integracao.js
│   │   │   │   │   │   │   │   │   ├── 10-celular.js
│   │   │   │   │   │   │   │   │   ├── 11-lab-base.js
│   │   │   │   │   │   │   │   │   ├── 12-lab-mapa.js
│   │   │   │   │   │   │   │   │   ├── 13-lab-previa.js
│   │   │   │   │   │   │   │   │   ├── 14-lab-pesquisa.js
│   │   │   │   │   │   │   │   │   ├── 15-lab-comparar.js
│   │   │   │   │   │   │   │   │   ├── 15a-tar.js
│   │   │   │   │   │   │   │   │   ├── 16-lab-ferramentas.js
│   │   │   │   │   │   │   │   │   ├── 17-lab-termux.js
│   │   │   │   │   │   │   │   │   └── 18-lab-desmontar.js
│   │   │   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   │   │   │   └── pako.min.js
│   │   │   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   │   │   └── LEIA-ME.md
│   │   │   │   │   │   │   ├── arrumador.html
│   │   │   │   │   │   │   ├── colador.html
│   │   │   │   │   │   │   ├── dissecador.html
│   │   │   │   │   │   │   ├── dividir-juntar.html
│   │   │   │   │   │   │   ├── faxina.html
│   │   │   │   │   │   │   ├── iara-suite.html
│   │   │   │   │   │   │   ├── juntador.html
│   │   │   │   │   │   │   ├── mapeador.html
│   │   │   │   │   │   │   ├── meu-projeto.html
│   │   │   │   │   │   │   ├── montador.html
│   │   │   │   │   │   │   ├── numerador.html
│   │   │   │   │   │   │   ├── picotador.html
│   │   │   │   │   │   │   ├── preparador.html
│   │   │   │   │   │   │   ├── projeto-lab.html
│   │   │   │   │   │   │   └── replicador.html
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   │   │   ├── 20-importar.js
│   │   │   │   │   │   │   ├── 30-analise.js
│   │   │   │   │   │   │   ├── 40-plano.js
│   │   │   │   │   │   │   ├── 50-comparar.js
│   │   │   │   │   │   │   ├── 60-ferramentas.js
│   │   │   │   │   │   │   ├── 70-ia.js
│   │   │   │   │   │   │   ├── 75-memoria.js
│   │   │   │   │   │   │   ├── 80-terminal.js
│   │   │   │   │   │   │   ├── 90-lab-ponte.js
│   │   │   │   │   │   │   ├── 91-lab-base.js
│   │   │   │   │   │   │   ├── 92-lab-mapa.js
│   │   │   │   │   │   │   ├── 93-lab-previa.js
│   │   │   │   │   │   │   ├── 94-lab-desmontar.js
│   │   │   │   │   │   │   ├── 95-fatiador.js
│   │   │   │   │   │   │   ├── 96-recuperar.js
│   │   │   │   │   │   │   ├── 96e-editar.js
│   │   │   │   │   │   │   ├── 96f-ponte-studio.js
│   │   │   │   │   │   │   ├── 96g-repo.js
│   │   │   │   │   │   │   ├── 97-brincar.js
│   │   │   │   │   │   │   ├── 98-combinar.js
│   │   │   │   │   │   │   ├── 98w-desembrulhar.js
│   │   │   │   │   │   │   ├── 98x-raiox.js
│   │   │   │   │   │   │   ├── 98x2-raiox-mais.js
│   │   │   │   │   │   │   ├── 98y-grupos.js
│   │   │   │   │   │   │   ├── 98z-navegar.js
│   │   │   │   │   │   │   ├── 99-app.js
│   │   │   │   │   │   │   ├── sk-repo.js
│   │   │   │   │   │   │   └── tema.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── receita-montar/
│   │   │   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   │   │   └── 40-ferramentas.js
│   │   │   │   │   │   │   │   ├── montar.py
│   │   │   │   │   │   │   │   ├── PEDIDO-PARA-A-IA.txt
│   │   │   │   │   │   │   │   ├── RECEITA-MONTAR.md
│   │   │   │   │   │   │   │   └── receita.json
│   │   │   │   │   │   │   ├── faxina-painel.zip
│   │   │   │   │   │   │   ├── faxina-rapida.zip
│   │   │   │   │   │   │   ├── juntar.py
│   │   │   │   │   │   │   ├── kit-replit.cjs
│   │   │   │   │   │   │   ├── organizar.py
│   │   │   │   │   │   │   ├── servir.py
│   │   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   │   ├── lib/
│   │   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   │   ├── cb1.png
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.txt
│   │   │   │   │   │   └── README.md
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── navegador-sk/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   └── sw.js
│   │   │   │   │   ├── backup-pc.html
│   │   │   │   │   ├── banco-neon.html
│   │   │   │   │   ├── chat-leve.html
│   │   │   │   │   ├── colador-links.html
│   │   │   │   │   ├── colecionador.html
│   │   │   │   │   ├── comparador.html
│   │   │   │   │   ├── desmontador-backup.html
│   │   │   │   │   ├── desmontador-codigo.html
│   │   │   │   │   ├── faxina-projetos.html
│   │   │   │   │   ├── laboratorio.html
│   │   │   │   │   ├── meu-caminho.html
│   │   │   │   │   ├── monta-projeto.html
│   │   │   │   │   ├── montador-universal.html
│   │   │   │   │   ├── organizador-codigos.html
│   │   │   │   │   ├── raio-x-zip.html
│   │   │   │   │   ├── testador-apis.html
│   │   │   │   │   └── testar-ia.html
│   │   │   │   └── index.html
│   │   │   ├── lib/
│   │   │   │   └── jszip.min.js
│   │   │   ├── meu-chat/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── docs/
│   │   │   │   │   ├── cacabug.md
│   │   │   │   │   ├── laboratorio.md
│   │   │   │   │   ├── meuchat.md
│   │   │   │   │   ├── minisk.md
│   │   │   │   │   └── sk-juridico-html.md
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   ├── ferramentas-lista.js
│   │   │   │   │   │   ├── ferramentas-montadas.js
│   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   ├── guia-versoes.js
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   ├── kits-terminal.js
│   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   ├── 00-base.js
│   │   │   │   │   ├── 10-banco.js
│   │   │   │   │   ├── 11-online.js
│   │   │   │   │   ├── 12-nuvem.js
│   │   │   │   │   ├── 13-aovivo.js
│   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   ├── 16-ver-nuvem.js
│   │   │   │   │   ├── 20-provedores.js
│   │   │   │   │   ├── 30-memoria.js
│   │   │   │   │   ├── 33-contextos.js
│   │   │   │   │   ├── 34-guia.js
│   │   │   │   │   ├── 35-jeito.js
│   │   │   │   │   ├── 36-gasto.js
│   │   │   │   │   ├── 37-arquivos.js
│   │   │   │   │   ├── 37-limpo.js
│   │   │   │   │   ├── 38-codigos.js
│   │   │   │   │   ├── 38-voz-conversa.js
│   │   │   │   │   ├── 39-qr.js
│   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   ├── 41-pronto.js
│   │   │   │   │   ├── 42-testar.js
│   │   │   │   │   ├── 43-links.js
│   │   │   │   │   ├── 44-docs.js
│   │   │   │   │   ├── 45-mesa.js
│   │   │   │   │   ├── 50-internet.js
│   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   ├── 70-texto.js
│   │   │   │   │   ├── 80-chat.js
│   │   │   │   │   ├── 85-config.js
│   │   │   │   │   ├── 86-ver-arquivo.js
│   │   │   │   │   ├── 87-cofre.js
│   │   │   │   │   ├── 88-repo-terminal.js
│   │   │   │   │   ├── 89-kits.js
│   │   │   │   │   ├── 90-backup.js
│   │   │   │   │   ├── 91-restaurar.js
│   │   │   │   │   ├── 95-ponte-lab.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   └── nuvem-embutida.js
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.txt
│   │   │   │   ├── manifest.json
│   │   │   │   ├── README.md
│   │   │   │   ├── sw.js
│   │   │   │   └── voz-francisco.py
│   │   │   ├── mini-juridico/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── estudio-historias/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   │   │   ├── 20-caso.js
│   │   │   │   │   │   │   ├── 30-roteiro.js
│   │   │   │   │   │   │   ├── 40-voz.js
│   │   │   │   │   │   │   ├── 42-som.js
│   │   │   │   │   │   │   ├── 44-voz-ia.js
│   │   │   │   │   │   │   ├── 46-musica.js
│   │   │   │   │   │   │   ├── 47-voz-clonada.js
│   │   │   │   │   │   │   ├── 50-imagens.js
│   │   │   │   │   │   │   ├── 52-imagens-ia.js
│   │   │   │   │   │   │   ├── 60-video.js
│   │   │   │   │   │   │   ├── 70-config.js
│   │   │   │   │   │   │   ├── 75-arrumar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── kits/
│   │   │   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   │   │   └── faxina-termux.sh
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── instalar-voz-clonada.bat
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   ├── manifest.json
│   │   │   │   │   │   ├── voz-clonada.py
│   │   │   │   │   │   └── voz-francisco.py
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── navegador-sk/
│   │   │   │   │   │   ├── css/
│   │   │   │   │   │   │   └── estilo.css
│   │   │   │   │   │   ├── icones/
│   │   │   │   │   │   │   └── icone.svg
│   │   │   │   │   │   ├── js/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-busca.js
│   │   │   │   │   │   │   ├── 20-traducao.js
│   │   │   │   │   │   │   ├── 30-leitura.js
│   │   │   │   │   │   │   ├── 40-pagina.js
│   │   │   │   │   │   │   ├── 50-guardar.js
│   │   │   │   │   │   │   └── 90-inicio.js
│   │   │   │   │   │   ├── index.html
│   │   │   │   │   │   ├── LEIA-ME.md
│   │   │   │   │   │   └── manifest.json
│   │   │   │   │   ├── banco-neon.html
│   │   │   │   │   ├── calculadora-sentenca.html
│   │   │   │   │   ├── colador.html
│   │   │   │   │   ├── comunicacoes.html
│   │   │   │   │   ├── conversor-indices.html
│   │   │   │   │   ├── datajud.html
│   │   │   │   │   ├── extrator-juridico.html
│   │   │   │   │   ├── extrator-regras.html
│   │   │   │   │   ├── extrator.html
│   │   │   │   │   ├── gerenciador-chaves.html
│   │   │   │   │   ├── leitor-md.html
│   │   │   │   │   ├── limpador.html
│   │   │   │   │   ├── mapa-rotas.html
│   │   │   │   │   ├── montador-padroes.html
│   │   │   │   │   ├── montador.html
│   │   │   │   │   ├── perito.html
│   │   │   │   │   ├── testar-ia.html
│   │   │   │   │   ├── token-pdpj.html
│   │   │   │   │   ├── transcrever.html
│   │   │   │   │   └── um-por-um.html
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── ferr/
│   │   │   │   │   │   │   ├── banco-neon_html.js
│   │   │   │   │   │   │   ├── calculadora-sentenca_html.js
│   │   │   │   │   │   │   ├── colador_html.js
│   │   │   │   │   │   │   ├── comunicacoes_html.js
│   │   │   │   │   │   │   ├── conversor-indices_html.js
│   │   │   │   │   │   │   ├── datajud_html.js
│   │   │   │   │   │   │   ├── estudio-historias.js
│   │   │   │   │   │   │   ├── extrator_html.js
│   │   │   │   │   │   │   ├── extrator-juridico_html.js
│   │   │   │   │   │   │   ├── extrator-regras_html.js
│   │   │   │   │   │   │   ├── gerenciador-chaves_html.js
│   │   │   │   │   │   │   ├── leitor-md_html.js
│   │   │   │   │   │   │   ├── limpador_html.js
│   │   │   │   │   │   │   ├── mapa-rotas_html.js
│   │   │   │   │   │   │   ├── montador_html.js
│   │   │   │   │   │   │   ├── montador-padroes_html.js
│   │   │   │   │   │   │   ├── navegador-sk.js
│   │   │   │   │   │   │   ├── perito_html.js
│   │   │   │   │   │   │   ├── testar-ia_html.js
│   │   │   │   │   │   │   ├── token-pdpj_html.js
│   │   │   │   │   │   │   └── transcrever_html.js
│   │   │   │   │   │   ├── conta-neon.js
│   │   │   │   │   │   ├── nuvem-neon.js
│   │   │   │   │   │   ├── playground-replit.js
│   │   │   │   │   │   ├── previa-viva.js
│   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   ├── reconhecer.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── segredos.js
│   │   │   │   │   │   └── sk-backup.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 02-tema.js
│   │   │   │   │   ├── 10-ia.js
│   │   │   │   │   ├── 11-saldo.js
│   │   │   │   │   ├── 12-online.js
│   │   │   │   │   ├── 12-voz.js
│   │   │   │   │   ├── 13-nuvem.js
│   │   │   │   │   ├── 14-entrada.js
│   │   │   │   │   ├── 15-importar.js
│   │   │   │   │   ├── 16-internet.js
│   │   │   │   │   ├── 17-banco.js
│   │   │   │   │   ├── 18-texto.js
│   │   │   │   │   ├── 19-bd.js
│   │   │   │   │   ├── 20-processar.js
│   │   │   │   │   ├── 21-motor.js
│   │   │   │   │   ├── 22-drive.js
│   │   │   │   │   ├── 23-processar-abas.js
│   │   │   │   │   ├── 25-regras.js
│   │   │   │   │   ├── 30-editor.js
│   │   │   │   │   ├── 35-docx.js
│   │   │   │   │   ├── 40-conversa.js
│   │   │   │   │   ├── 42-voz-conversa.js
│   │   │   │   │   ├── 45-clientes.js
│   │   │   │   │   ├── 50-documentos.js
│   │   │   │   │   ├── 52-github.js
│   │   │   │   │   ├── 55-biblioteca.js
│   │   │   │   │   ├── 56-restaurar.js
│   │   │   │   │   ├── 60-codigos.js
│   │   │   │   │   ├── 70-ferramentas.js
│   │   │   │   │   ├── 72-terminal-pc.js
│   │   │   │   │   ├── 80-config.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── conta-neon-embutida.js
│   │   │   │   │   ├── janela-pc.js
│   │   │   │   │   ├── nuvem-embutida.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── kits/
│   │   │   │   │   └── voz-francisco.py
│   │   │   │   ├── lib/
│   │   │   │   │   ├── jszip-LICENSE.md
│   │   │   │   │   └── jszip.min.js
│   │   │   │   ├── netlify/
│   │   │   │   │   └── functions/
│   │   │   │   │       └── datajud.js
│   │   │   │   ├── ollama/
│   │   │   │   │   ├── arrumar-tudo-pc.bat
│   │   │   │   │   ├── arrumar-tudo-termux.sh
│   │   │   │   │   ├── consertar-ollama-pc.bat
│   │   │   │   │   ├── consertar-ollama-termux.sh
│   │   │   │   │   ├── faxina-pc.bat
│   │   │   │   │   └── faxina-termux.sh
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   ├── netlify.toml
│   │   │   │   ├── per1.png
│   │   │   │   ├── README.md
│   │   │   │   └── sw.js
│   │   │   ├── mini-sk/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── ferramentas/
│   │   │   │   │   ├── cloud/
│   │   │   │   │   │   ├── analisador-v2.html
│   │   │   │   │   │   ├── analisador.html
│   │   │   │   │   │   ├── caca-sql.html
│   │   │   │   │   │   ├── cofre-config.html
│   │   │   │   │   │   ├── colecionador-codigo.html
│   │   │   │   │   │   ├── comandos-termux.html
│   │   │   │   │   │   ├── conversor-imagem.html
│   │   │   │   │   │   ├── desmontador-backup.html
│   │   │   │   │   │   ├── destravar-html.html
│   │   │   │   │   │   ├── detector-api.html
│   │   │   │   │   │   ├── divisor-html.html
│   │   │   │   │   │   ├── juntador-plus.html
│   │   │   │   │   │   ├── juntador.html
│   │   │   │   │   │   ├── leitor-universal.html
│   │   │   │   │   │   ├── monica-guia.html
│   │   │   │   │   │   ├── monica-passo.html
│   │   │   │   │   │   ├── monta-projeto.html
│   │   │   │   │   │   ├── montador-modulos.html
│   │   │   │   │   │   ├── oficina-processo.html
│   │   │   │   │   │   ├── procurar-substituir.html
│   │   │   │   │   │   ├── raio-x-pasta.html
│   │   │   │   │   │   ├── receitas-prontas.html
│   │   │   │   │   │   ├── sem-chiclete.html
│   │   │   │   │   │   └── tsx-para-html.html
│   │   │   │   │   ├── banco-neon.html
│   │   │   │   │   ├── dissecador.html
│   │   │   │   │   ├── dividir-juntar.html
│   │   │   │   │   ├── laboratorio-visual.html
│   │   │   │   │   ├── mapeador.html
│   │   │   │   │   ├── meu-projeto.html
│   │   │   │   │   └── passo-a-passo-neon.html
│   │   │   │   ├── icons/
│   │   │   │   │   ├── icon-192.png
│   │   │   │   │   └── icon-512.png
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   ├── lab/
│   │   │   │   │   │   │   ├── 30-analise.js
│   │   │   │   │   │   │   └── 50-comparar.js
│   │   │   │   │   │   ├── picotador/
│   │   │   │   │   │   │   ├── 00-base.js
│   │   │   │   │   │   │   ├── 10-ler.js
│   │   │   │   │   │   │   ├── 20-projetos.js
│   │   │   │   │   │   │   └── 30-mensagens.js
│   │   │   │   │   │   ├── suas/
│   │   │   │   │   │   │   ├── comparador.js
│   │   │   │   │   │   │   ├── corretor.js
│   │   │   │   │   │   │   ├── faxina.js
│   │   │   │   │   │   │   ├── laboratorio.js
│   │   │   │   │   │   │   ├── lista.js
│   │   │   │   │   │   │   └── organizador.js
│   │   │   │   │   │   ├── acorn.min.js
│   │   │   │   │   │   ├── banco-kit.js
│   │   │   │   │   │   ├── cofre-arquivo.js
│   │   │   │   │   │   ├── expo-core.js
│   │   │   │   │   │   ├── ferr-embutidas.js
│   │   │   │   │   │   ├── guia-maikon.js
│   │   │   │   │   │   ├── jszip.min.js
│   │   │   │   │   │   ├── junto-app-src.js
│   │   │   │   │   │   ├── nacl-fast.min.js
│   │   │   │   │   │   ├── nome-por-dentro.js
│   │   │   │   │   │   ├── oficina-motor.js
│   │   │   │   │   │   ├── plano-core.js
│   │   │   │   │   │   ├── ponte-termux.cjs.txt
│   │   │   │   │   │   ├── receita-core.js
│   │   │   │   │   │   ├── receitas-guardar.js
│   │   │   │   │   │   ├── receitas-leitor.js
│   │   │   │   │   │   ├── receitas-prontas.js
│   │   │   │   │   │   ├── saldo-comum.js
│   │   │   │   │   │   ├── selar.js
│   │   │   │   │   │   ├── sk-backup.js
│   │   │   │   │   │   ├── sk-banco-src.js
│   │   │   │   │   │   ├── sk-banco.js
│   │   │   │   │   │   ├── tabelas-apps-sql.js
│   │   │   │   │   │   └── voz-conversa.js
│   │   │   │   │   ├── 00-core.js
│   │   │   │   │   ├── 00c-ferr-dentro.js
│   │   │   │   │   ├── 04-conta.js
│   │   │   │   │   ├── 10-fs.js
│   │   │   │   │   ├── 20-zip.js
│   │   │   │   │   ├── 30-highlight.js
│   │   │   │   │   ├── 40-editor.js
│   │   │   │   │   ├── 50-tree.js
│   │   │   │   │   ├── 60-preview.js
│   │   │   │   │   ├── 61-tsx.js
│   │   │   │   │   ├── 70-search.js
│   │   │   │   │   ├── 80-ai.js
│   │   │   │   │   ├── 80b-web.js
│   │   │   │   │   ├── 81-gasto.js
│   │   │   │   │   ├── 81b-pronto.js
│   │   │   │   │   ├── 81c-saldo-voz.js
│   │   │   │   │   ├── 83-voz.js
│   │   │   │   │   ├── 84-ponte.js
│   │   │   │   │   ├── 85-checkpoints.js
│   │   │   │   │   ├── 86-terminal.js
│   │   │   │   │   ├── 86b-node.js
│   │   │   │   │   ├── 86c-termux.js
│   │   │   │   │   ├── 86d-kits.js
│   │   │   │   │   ├── 86e-atalhos.js
│   │   │   │   │   ├── 86f-pasta-viva.js
│   │   │   │   │   ├── 86g-largura.js
│   │   │   │   │   ├── 86g-saude-pc.js
│   │   │   │   │   ├── 86h-navegador.js
│   │   │   │   │   ├── 86h-node-extra.js
│   │   │   │   │   ├── 86i-comandos-cb.js
│   │   │   │   │   ├── 86i-node-rodar.js
│   │   │   │   │   ├── 87-banco.js
│   │   │   │   │   ├── 87-links.js
│   │   │   │   │   ├── 87b-esquema.js
│   │   │   │   │   ├── 87c-ferramentas.js
│   │   │   │   │   ├── 87d-ferr-projeto.js
│   │   │   │   │   ├── 87e-ligar.js
│   │   │   │   │   ├── 87f-cofre-gh.js
│   │   │   │   │   ├── 88-inventario.js
│   │   │   │   │   ├── 89-config.js
│   │   │   │   │   ├── 89b-cacador.js
│   │   │   │   │   ├── 90-github.js
│   │   │   │   │   ├── 91-acoes.js
│   │   │   │   │   ├── 91b-publicar.js
│   │   │   │   │   ├── 91c-projetos-gh.js
│   │   │   │   │   ├── 92-playground.js
│   │   │   │   │   ├── 92c-importar.js
│   │   │   │   │   ├── 93-conversa.js
│   │   │   │   │   ├── 94-fatiador.js
│   │   │   │   │   ├── 95-pwa.js
│   │   │   │   │   ├── 96-apk.js
│   │   │   │   │   ├── 96b-eas.js
│   │   │   │   │   ├── 96c-preparar.js
│   │   │   │   │   ├── 96d-exe-minisk.js
│   │   │   │   │   ├── 96e-exe-python.js
│   │   │   │   │   ├── 97-analise.js
│   │   │   │   │   ├── 97b-cacabug.js
│   │   │   │   │   ├── 97c-modularizar.js
│   │   │   │   │   ├── 97d-faxina.js
│   │   │   │   │   ├── 97f-faxina-pc.js
│   │   │   │   │   ├── 98-api.js
│   │   │   │   │   ├── 98b-rotas.js
│   │   │   │   │   ├── 98c-montar.js
│   │   │   │   │   ├── 98d-montar-painel.js
│   │   │   │   │   ├── 98e-tocar-mudar.js
│   │   │   │   │   ├── 98f-simular.js
│   │   │   │   │   ├── 98g-tudo.js
│   │   │   │   │   ├── 98h-suas.js
│   │   │   │   │   ├── 98i-oficina.js
│   │   │   │   │   ├── 98j-banco-playground.js
│   │   │   │   │   ├── 98k-versao-pronta.js
│   │   │   │   │   ├── 98l-juntar.js
│   │   │   │   │   ├── 99-app.js
│   │   │   │   │   ├── 99b-ia-flutuante.js
│   │   │   │   │   ├── 99c-criar-com-ia.js
│   │   │   │   │   └── tema.js
│   │   │   │   ├── lib/
│   │   │   │   │   └── jszip.min.js
│   │   │   │   ├── index.html
│   │   │   │   ├── LEIA-ME.md
│   │   │   │   ├── manifest.json
│   │   │   │   └── README.md
│   │   │   ├── um-por-um/
│   │   │   │   ├── css/
│   │   │   │   │   └── app.css
│   │   │   │   ├── docs/
│   │   │   │   │   └── LEIA-ME.md
│   │   │   │   ├── js/
│   │   │   │   │   ├── lib/
│   │   │   │   │   │   └── jszip.min.js
│   │   │   │   │   ├── 00-base.js
│   │   │   │   │   ├── 10-projeto.js
│   │   │   │   │   ├── 20-mapa.js
│   │   │   │   │   ├── 30-fatiar.js
│   │   │   │   │   ├── 40-ia.js
│   │   │   │   │   ├── 41-voz-kit.js
│   │   │   │   │   ├── 45-rascunho.js
│   │   │   │   │   ├── 46-molde.js
│   │   │   │   │   ├── 47-nuvem.js
│   │   │   │   │   ├── 50-converter.js
│   │   │   │   │   ├── 55-previa-viva.js
│   │   │   │   │   ├── 60-previa.js
│   │   │   │   │   ├── 70-terminal.js
│   │   │   │   │   └── 99-app.js
│   │   │   │   └── index.html
│   │   │   ├── calculadora-sentenca.html
│   │   │   ├── colador.html
│   │   │   ├── colecionador-receitas.html
│   │   │   ├── colecionador.html
│   │   │   ├── comparador.html
│   │   │   ├── juntador.html
│   │   │   ├── laboratorio.html
│   │   │   ├── montador-universal.html
│   │   │   ├── organizador.html
│   │   │   └── verificador-citacoes.html
│   │   ├── cacador-erros.js
│   │   ├── favicon.svg
│   │   ├── icon-192.png
│   │   ├── icon-384.png
│   │   ├── icon-512.png
│   │   ├── icon-96.png
│   │   ├── manifest.json
│   │   ├── medidor.js
│   │   ├── ollama.html
│   │   ├── opengraph.jpg
│   │   ├── plano-b.js
│   │   ├── robots.txt
│   │   ├── sk-porteiro.js
│   │   └── sw.js
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   │   ├── accordion.tsx
│   │   │   │   ├── alert-dialog.tsx
│   │   │   │   ├── alert.tsx
│   │   │   │   ├── aspect-ratio.tsx
│   │   │   │   ├── avatar.tsx
│   │   │   │   ├── badge.tsx
│   │   │   │   ├── breadcrumb.tsx
│   │   │   │   ├── button-group.tsx
│   │   │   │   ├── button.tsx
│   │   │   │   ├── calendar.tsx
│   │   │   │   ├── card.tsx
│   │   │   │   ├── carousel.tsx
│   │   │   │   ├── chart.tsx
│   │   │   │   ├── checkbox.tsx
│   │   │   │   ├── collapsible.tsx
│   │   │   │   ├── command.tsx
│   │   │   │   ├── context-menu.tsx
│   │   │   │   ├── dialog.tsx
│   │   │   │   ├── drawer.tsx
│   │   │   │   ├── dropdown-menu.tsx
│   │   │   │   ├── empty.tsx
│   │   │   │   ├── field.tsx
│   │   │   │   ├── form.tsx
│   │   │   │   ├── hover-card.tsx
│   │   │   │   ├── input-group.tsx
│   │   │   │   ├── input-otp.tsx
│   │   │   │   ├── input.tsx
│   │   │   │   ├── item.tsx
│   │   │   │   ├── kbd.tsx
│   │   │   │   ├── label.tsx
│   │   │   │   ├── menubar.tsx
│   │   │   │   ├── navigation-menu.tsx
│   │   │   │   ├── pagination.tsx
│   │   │   │   ├── popover.tsx
│   │   │   │   ├── progress.tsx
│   │   │   │   ├── radio-group.tsx
│   │   │   │   ├── resizable.tsx
│   │   │   │   ├── scroll-area.tsx
│   │   │   │   ├── select.tsx
│   │   │   │   ├── separator.tsx
│   │   │   │   ├── sheet.tsx
│   │   │   │   ├── sidebar.tsx
│   │   │   │   ├── skeleton.tsx
│   │   │   │   ├── slider.tsx
│   │   │   │   ├── sonner.tsx
│   │   │   │   ├── spinner.tsx
│   │   │   │   ├── switch.tsx
│   │   │   │   ├── table.tsx
│   │   │   │   ├── tabs.tsx
│   │   │   │   ├── textarea.tsx
│   │   │   │   ├── toast.tsx
│   │   │   │   ├── toaster.tsx
│   │   │   │   ├── toggle-group.tsx
│   │   │   │   ├── toggle.tsx
│   │   │   │   └── tooltip.tsx
│   │   │   ├── chave-ajuda.tsx
│   │   │   ├── ollama-card.tsx
│   │   │   ├── pwa-install.tsx
│   │   │   ├── theme-provider.tsx
│   │   │   ├── theme-toggle.tsx
│   │   │   └── tiptap-editor.tsx
│   │   ├── hooks/
│   │   │   ├── use-mobile.tsx
│   │   │   └── use-toast.ts
│   │   ├── lib/
│   │   │   ├── chaves.ts
│   │   │   ├── legal-formatter.ts
│   │   │   ├── queryClient.ts
│   │   │   ├── sync-storage.ts
│   │   │   └── utils.ts
│   │   ├── pages/
│   │   │   ├── admin.tsx
│   │   │   ├── assinatura.tsx
│   │   │   ├── auditoria-financeira.tsx
│   │   │   ├── codigo.tsx
│   │   │   ├── colaborativo.tsx
│   │   │   ├── comparador-juridico.tsx
│   │   │   ├── comunicacoes-cnj.tsx
│   │   │   ├── configuracoes.tsx
│   │   │   ├── consulta-corporativo.tsx
│   │   │   ├── consulta-pdpj.tsx
│   │   │   ├── consulta-processual.tsx
│   │   │   ├── ementas.tsx
│   │   │   ├── escritorio.tsx
│   │   │   ├── ferramentas.tsx
│   │   │   ├── filtrador.tsx
│   │   │   ├── historico.tsx
│   │   │   ├── jurisprudencia.tsx
│   │   │   ├── legal-assistant.tsx
│   │   │   ├── login.tsx
│   │   │   ├── not-found.tsx
│   │   │   ├── painel-processos.tsx
│   │   │   ├── pje.tsx
│   │   │   ├── playground.tsx
│   │   │   ├── prazos.tsx
│   │   │   ├── previdenciario.tsx
│   │   │   ├── robo-djen.tsx
│   │   │   ├── status.tsx
│   │   │   ├── templates-juridicos.tsx
│   │   │   ├── token-generator.tsx
│   │   │   └── tramitacao.tsx
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── 404.html
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
├── electron/
│   ├── antigo-package.json
│   ├── antigo-preload.js
│   ├── main-antigo-1.7.0.js
│   ├── main.cjs
│   ├── ponte.cjs
│   ├── preload.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── ferramentas/
│   ├── permissoes-android.cjs
│   └── voltar-android.cjs
├── icons/
│   ├── apple-touch-icon.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-32.png
│   ├── icon-384.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon.svg
│   ├── maskable-192.png
│   ├── maskable-512.png
│   └── maskable.svg
├── server/
│   ├── lib/
│   │   ├── .gitkeep
│   │   └── logger.ts
│   ├── middleware/
│   │   └── jwt-auth.ts
│   ├── middlewares/
│   │   └── .gitkeep
│   ├── routes/
│   │   ├── ai.ts
│   │   ├── assinatura.ts
│   │   ├── auth-jwt.ts
│   │   ├── colaborativo.ts
│   │   ├── compat.ts
│   │   ├── crud.ts
│   │   ├── drive-sync.ts
│   │   ├── extra.ts
│   │   ├── health.ts
│   │   ├── index.ts
│   │   ├── integracoes.ts
│   │   ├── jurisprudencia.ts
│   │   ├── ollama.ts
│   │   ├── pje.ts
│   │   ├── prazos.ts
│   │   ├── settings.ts
│   │   ├── status.ts
│   │   └── upload.ts
│   ├── app.ts
│   ├── cacador-erros.ts
│   ├── file-storage.ts
│   ├── gemini-ponte.ts
│   ├── gemini-reserva.ts
│   ├── index.ts
│   ├── local-config.ts
│   └── storage.ts
├── shared/
│   ├── db.ts
│   ├── modelos-ia.ts
│   └── schema.ts
├── .gitignore
├── .npmrc
├── build-server.mjs
├── capacitor.config.ts
├── COMO-MONTAR-18-12.md
├── drizzle.config.ts
├── favicon.ico
├── index.html
├── iniciar.mjs
├── LEIA-ME-1.7.1.md
├── LEIA-ME.md
├── manifest.json
├── package.json
├── PLANO.md
├── RECEITA.md
├── service-worker.js
├── tsconfig.json
└── vite.config.ts
```
