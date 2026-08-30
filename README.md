# Meu Blog (Hugo)

Blog estático, minimalista, com posts em markdown, código com highlight, imagens, tags, arquivo por data e busca (Pagefind). Deploy automático no GitHub Pages a cada push.

## Antes de publicar — 3 ajustes

1. **`hugo.toml`**: troque `baseURL` pelo seu domínio (ex. `https://seudominio.com.br/`), e ajuste `title`, `params.description` e `params.author`.
2. Apague os dois posts de exemplo em `content/posts/` quando quiser (ou deixe como referência).
3. Nada mais — não precisa configurar mais nada no código.

## Como publicar (primeira vez)

```bash
cd meublog
git init
git add .
git commit -m "primeiro commit do blog"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

No GitHub, no repositório:

1. **Settings → Pages → Build and deployment → Source**: escolha **GitHub Actions** (não "Deploy from a branch"). O workflow em `.github/workflows/hugo.yml` já faz o resto sozinho a partir do próximo push.
2. **Settings → Pages → Custom domain**: digite seu domínio e salve.
3. No seu provedor de DNS, aponte o domínio pro GitHub:
   - Domínio raiz (`seudominio.com.br`): registros **A** apontando para `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - Subdomínio (`blog.seudominio.com.br`): registro **CNAME** apontando para `SEU_USUARIO.github.io`.
4. Espere o DNS propagar (minutos a poucas horas) e marque **Enforce HTTPS** nas configurações do Pages.

Depois disso, todo `git push` na branch `main` builda e publica sozinho — incluindo a busca, que é reindexada a cada deploy.

## Como escrever um post novo

```bash
hugo new content posts/nome-do-post.md
```

Isso cria `content/posts/nome-do-post.md` com um cabeçalho pronto. Edite:

```markdown
---
title: "Título do post"
date: 2026-08-30
tags: ["tag1", "tag2"]
draft: false        # mude de true pra false quando quiser publicar
---

Seu texto aqui, em markdown normal.
```

- **Código**: use crase tripla com a linguagem, ex. ` ```python `. Highlight automático.
- **Imagens**: se quiser incluir imagem, crie uma pasta em vez de um arquivo solto — `content/posts/nome-do-post/index.md` — e coloque a imagem na mesma pasta. Referencie com `![alt](nome-da-imagem.jpg)`.
- Depois é só `git add . && git commit -m "novo post" && git push`. Publica sozinho.

## Testar localmente antes de publicar

```bash
hugo server -D
```

Abre em `http://localhost:1313`. `-D` mostra também os rascunhos (`draft: true`). A busca (Pagefind) **não funciona no servidor local** — só no site publicado, porque o índice é gerado no build.

## Onde cada requisito foi resolvido

- **Tema simples, conteúdo em primeiro lugar**: CSS próprio e minimalista em `static/css/style.css` — tipografia grande, sem elementos decorativos. Fácil de trocar depois.
- **Publicar fácil, com imagem e código**: `hugo new content posts/...` + markdown puro.
- **Busca por palavra**: página `/busca/`, via Pagefind (roda 100% no navegador, sem servidor).
- **Filtro por tag**: páginas `/tags/` e `/tags/<tag>/`.
- **Filtro por data**: página `/arquivo/`, agrupada por ano.
- **Domínio próprio, de graça**: GitHub Pages com custom domain (ver acima).
