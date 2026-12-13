# Site Derick Pereira Bachieti (deerick)

Site de uma página só, em HTML puro. Não tem build, não precisa instalar nada.

## Os 3 arquivos

- `index.html` — o site inteiro
- `vercel.json` — diz para a Vercel publicar como site simples
- `README.md` — este guia

**Os 3 precisam ficar na raiz do repositório do GitHub**, soltos, e não dentro de uma pasta.

## Publicar na Vercel, passo a passo

1. No GitHub, abra o repositório e confira: ao entrar, você deve ver `index.html`, `vercel.json` e `README.md` logo na primeira tela. Se estiverem dentro de uma pasta, mova para fora.
2. Entre em vercel.com e clique em **Add New → Project**.
3. Escolha o repositório e clique em **Import**.
4. Na tela de configuração, deixe assim:
   - **Framework Preset:** Other
   - **Root Directory:** vazio (`./`)
   - **Build Command:** vazio
   - **Output Directory:** vazio
   - **Install Command:** vazio
5. Clique em **Deploy**. Em cerca de um minuto aparece o link do site.

## Se der erro

- **Página 404:** o `index.html` não está na raiz do repositório, ou o nome está diferente. Tem que ser `index.html`, tudo minúsculo.
- **Erro de build:** em *Settings → General*, deixe Build Command, Output Directory e Install Command vazios, e Framework em Other. Depois clique em *Deployments → Redeploy*.
- **Erro no `vercel.json`:** apague o arquivo. O site funciona sem ele.
- **Fotos ou fontes sumiram:** o site usa Google Fonts, então precisa de internet. As fotos já estão dentro do `index.html`.

## Domínio próprio

Na Vercel: **Project → Settings → Domains → Add**.

## Como editar

Abra o `index.html` no Bloco de Notas ou no VS Code, mude o texto e salve. No GitHub, suba o arquivo de novo (**Add file → Upload files**) e a Vercel atualiza sozinha.

- **WhatsApp:** procure `5527995029835`
- **Instagram:** procure `dericksites1`

## Ainda falta preencher

Procure por `[PREENCHER` no `index.html`:

1. Tipos de empresa que você já atendeu
2. Prazo do passo 2 em "Como funciona"
