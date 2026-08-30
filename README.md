# Meu Blog (Hugo)

Blog estático, minimalista, com posts em markdown, código com highlight, imagens, tags, arquivo por data e busca. Tema: [PaperMod](https://github.com/adityatelange/hugo-PaperMod) (vendorizado em `themes/PaperMod/`). Deploy automático no GitHub Pages a cada push.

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

1. **Settings → Pages → Build and deployment → Source**: escolha **GitHub Actions** (não "Deploy from a branch"). O workflow em `.github/workflows/hugo.yml` faz build + deploy sozinho a cada push na `main` (ou manualmente pela aba **Actions → Deploy Hugo site to GitHub Pages → Run workflow**).
2. **Domínio próprio** (faça só quando o DNS já estiver pronto — ver passo 3):
   - Crie o arquivo `static/CNAME` com **uma linha**, só o domínio (ex. `blog.seudominio.com.br`). O Hugo copia ele pro `public/` a cada build e o Pages passa a servir nesse domínio. **É a forma recomendada** com deploy via Actions (o campo "Custom domain" em Settings → Pages se preenche sozinho a partir dele).
3. No seu provedor de DNS, aponte o domínio pro GitHub:
   - Domínio raiz (`seudominio.com.br`): 4 registros **A** → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (e opcionalmente **AAAA** → `2606:50c0:8000::153` … `8003::153`).
   - Subdomínio (`blog.seudominio.com.br`): um registro **CNAME** → `SEU_USUARIO.github.io`.
4. Espere o DNS propagar (minutos a poucas horas). Em **Settings → Pages**, confirme que o domínio aparece verificado e marque **Enforce HTTPS**.

> Antes de configurar o domínio, o site já fica no ar em `https://SEU_USUARIO.github.io/icaro-blog/`. O workflow injeta o `--baseURL` certo automaticamente nos dois casos, então não precisa mexer no `baseURL` do `hugo.toml` pro deploy (ele só vale pra build local).

Depois disso, todo `git push` na branch `main` builda e publica sozinho — incluindo o índice da busca, refeito a cada deploy.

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

Abre em `http://localhost:1313`. `-D` mostra também os rascunhos (`draft: true`). A busca (nativa do PaperMod, via Fuse.js) **funciona no servidor local** — o índice `index.json` é gerado no próprio build.

## Onde cada requisito foi resolvido

- **Tema simples, conteúdo em primeiro lugar**: [PaperMod](https://github.com/adityatelange/hugo-PaperMod), configurado em `hugo.toml` (`[params]`). Modo claro/escuro automático, sem elementos decorativos. Ajustes de aparência vão em `hugo.toml`; overrides pontuais em `layouts/` na raiz do projeto.
- **Publicar fácil, com imagem e código**: `hugo new content posts/...` + markdown puro. Highlight de código via Chroma (`disableHLJS = true`).
- **Busca por palavra**: página `/busca/` (`layout: "search"`), busca nativa do PaperMod com Fuse.js sobre o `index.json` gerado no build.
- **Filtro por tag**: páginas `/tags/` e `/tags/<tag>/`.
- **Filtro por data**: página `/arquivo/`, agrupada por ano.
- **Domínio próprio, de graça**: GitHub Pages com custom domain (ver acima).
