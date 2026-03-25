# 🎮 GameZone – Guia Completo de Deploy

## Estrutura do Projeto

```
gamezone/
├── index.html          ← Site principal (este arquivo)
├── README.md           ← Este guia
└── jogos/              ← Pasta para seus jogos HTML
    ├── snake.html
    ├── tetris.html
    └── ...
```

---

## 🔐 PASSO 1 – Configure sua Senha de Admin

Abra o `index.html` e procure esta linha (linha ~310):

```js
const ADMIN_PASSWORD = "SUA_SENHA_AQUI";
```

Substitua `SUA_SENHA_AQUI` pela senha que quiser.  
Exemplo: `const ADMIN_PASSWORD = "MinhaSenha2024!";`

---

## 💰 PASSO 2 – Configure o Google AdSense

No `index.html`, substitua **todas** as ocorrências de:
- `ca-pub-XXXXXXXXXXXXXXXX` → pelo seu Publisher ID do AdSense
- `data-ad-slot="XXXXXXXXXX"` → pelo ID do bloco de anúncio

Você encontra esses dados em: https://adsense.google.com → Anúncios → Por unidade de anúncio

**Blocos criados no site:**
| Posição | Tamanho recomendado |
|---|---|
| Topo (banner) | Leaderboard 728x90 |
| Sidebar | Retângulo 160x240 |
| Dentro da grade | Retângulo 180x100 |
| Antes do jogo | Retângulo grande 336x280 |
| Anúncio recompensado | Retângulo grande 336x280 |

---

## 🌐 PASSO 3 – Subir no GitHub Pages (GRATUITO)

### 3.1 – Crie uma conta no GitHub
Acesse https://github.com e crie sua conta gratuita.

### 3.2 – Crie um repositório
1. Clique em **"New repository"**
2. Nome: `gamezone` (ou qualquer nome)
3. Marque **"Public"**
4. Clique **"Create repository"**

### 3.3 – Suba os arquivos
**Opção A – Pelo navegador (mais fácil):**
1. No repositório, clique em **"uploading an existing file"**
2. Arraste o `index.html` e a pasta `jogos/`
3. Clique **"Commit changes"**

**Opção B – Git (mais rápido para updates):**
```bash
git init
git add .
git commit -m "GameZone inicial"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/gamezone.git
git push -u origin main
```

### 3.4 – Ativar GitHub Pages
1. Vá em **Settings** do repositório
2. Menu lateral: **Pages**
3. Em "Source": selecione **"Deploy from a branch"**
4. Branch: **main** / Pasta: **/ (root)**
5. Clique **Save**

⏳ Aguarde 1-2 minutos. Seu site estará em:
```
https://SEU_USUARIO.github.io/gamezone
```

---

## 🎮 PASSO 4 – Adicionar Jogos

### Jogos locais (arquivos HTML):
1. Coloque o arquivo `.html` do jogo na pasta `jogos/`
2. Suba no GitHub (arraste pelo navegador ou use git)
3. No site, faça login como admin (botão ⚙ no canto superior direito)
4. Preencha o formulário com o caminho: `jogos/nome-do-jogo.html`

### Jogos externos (URLs):
- Cole direto a URL do jogo (ex: `https://playsnake.org`)
- Funciona apenas se o site do jogo permitir embed em iframe

---

## 👑 Como usar o Painel Admin

1. No site, clique no botão **⚙** no canto superior direito
2. Digite sua senha
3. O painel de administração aparece com formulário para adicionar jogos
4. Para remover um jogo: botão **✕** vermelho no card
5. **Exportar/Importar**: backup dos seus jogos em JSON

> ⚠️ O painel admin só aparece para você. Usuários comuns não veem.

---

## 💀 Sistema de Game Over / Anúncio Recompensado

Quando o jogador clica **"💀 Morri"**, aparece a tela de Game Over com:
- **📺 Assistir anúncio → continuar** (conta 5 segundos de ad)
- **🔄 Reiniciar do zero**
- **🏠 Voltar ao menu**

> 💡 **Integração automática**: Se seus jogos HTML usarem `postMessage`, você pode conectar automaticamente. Exemplo dentro do jogo HTML:
> ```js
> // Quando o jogador morrer, chame:
> window.parent.postMessage('game_over', '*');
> ```

---

## 🔧 Personalizações

### Mudar nome do site:
Procure `GameZone` e `GAME<em>ZONE</em>` no `index.html`

### Adicionar domínio próprio no GitHub Pages:
1. Compre um domínio (ex: Registro.br para .com.br ~R$40/ano)
2. GitHub → Settings → Pages → "Custom domain"
3. No seu provedor DNS, adicione um CNAME apontando para `SEU_USUARIO.github.io`

> ✅ Domínio próprio é necessário para aprovação plena no Google AdSense!

---

## ❓ Problemas Comuns

| Problema | Solução |
|---|---|
| Jogo não carrega no iframe | O site do jogo bloqueia embed (X-Frame-Options) — use jogos locais |
| AdSense não aparece | Aguarde aprovação do Google (pode levar dias) |
| Site não atualiza | Ctrl+Shift+R para forçar recarga |
| Jogos sumindo | Os jogos ficam no localStorage do navegador — use Exportar/Importar para backup |
