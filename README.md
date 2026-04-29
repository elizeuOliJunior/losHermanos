# 🥪 Los Hermanos — Site Institucional

Landing page do **Los Hermanos**, restaurante de lanches naturais com duas unidades em Valinhos, SP.

> Site estático em HTML, CSS e JavaScript puro. Zero dependências, zero build, performance máxima.

---

## 📁 Estrutura do projeto

```
los-hermanos-website/
├── public/
│   ├── index.html         # Página principal
│   └── img/
│       └── logo.png       # Logo da marca
├── .gitignore
├── package.json
├── vercel.json            # Configuração do deploy
└── README.md
```

A pasta `public/` é a raiz pública do site. Tudo que está dentro dela é servido pela Vercel.

---

## 🚀 Como rodar localmente

Você pode abrir o `public/index.html` direto no navegador (basta dar dois cliques), mas para o ambiente ficar mais próximo da produção, rode um servidor local:

```bash
# Opção 1 — npx (não precisa instalar nada)
npx serve public

# Opção 2 — Python (já vem instalado em quase todos os sistemas)
cd public && python3 -m http.server 3000
```

O site abre em `http://localhost:3000`.

---

## ☁️ Deploy na Vercel — passo a passo

### 1. Subir o código para o GitHub

Abra o terminal dentro da pasta do projeto e rode:

```bash
git init
git add .
git commit -m "Primeira versão do site Los Hermanos"
git branch -M main
```

Em seguida, crie um repositório novo no [GitHub](https://github.com/new) (pode deixar vazio, sem README) e copie a URL. Depois:

```bash
git remote add origin https://github.com/SEU-USUARIO/los-hermanos-website.git
git push -u origin main
```

### 2. Conectar à Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login com sua conta do GitHub.
2. Clique em **Add New → Project**.
3. Selecione o repositório `los-hermanos-website`.
4. Na tela de configuração:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./` (deixe o padrão)
   - **Build Command:** deixe vazio
   - **Output Directory:** `public`
5. Clique em **Deploy**.

Pronto. Em menos de 30 segundos, o site estará no ar com uma URL do tipo `los-hermanos-website.vercel.app`.

### 3. Domínio próprio (opcional)

Na Vercel, vá em **Settings → Domains** e adicione o domínio (ex: `loshermanos.com.br`). A Vercel mostra os registros DNS que você precisa cadastrar no provedor onde comprou o domínio (Registro.br, GoDaddy, etc.).

---

## 🔄 Atualizando o site

Sempre que quiser publicar uma alteração:

```bash
git add .
git commit -m "Descrição da mudança"
git push
```

A Vercel detecta o push automaticamente e faz o redeploy. Sem ação manual.

---

## ✏️ O que ainda precisa ser personalizado

Antes de publicar oficialmente, lembre-se de revisar dentro de `public/index.html`:

- **Endereços e horários** das duas unidades (atualmente fictícios)
- **Links do iFood e WhatsApp** (atualmente apontam para `#`)
- **Links de redes sociais** no rodapé
- **Sobrenomes dos fundadores** (se quiser exibir)
- **Meta tags de SEO** (description, og:image, etc.)

---

## 🛠️ Stack

- HTML5 + CSS3 + JavaScript Vanilla
- Google Fonts (Fraunces, Inter, Bebas Neue)
- Hospedagem: Vercel
- Sem bibliotecas, sem frameworks, sem build step.

---

## 👥 Fundadores

Daniel · Samuel · Enzo · Vicente

Cinco anos servindo Valinhos.
