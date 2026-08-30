---
title: "Como usar blocos de código"
date: 2026-08-15
tags: ["hugo", "dev"]
---

Blocos de código funcionam com highlight de sintaxe automático, só usar a cerca de crase tripla com a linguagem:

```python
def saudacao(nome):
    return f"Olá, {nome}!"

print(saudacao("mundo"))
```

E também funciona pra shell, JS, o que precisar:

```bash
hugo new content posts/nome-do-post.md
git add .
git commit -m "novo post"
git push
```

Não precisa instalar nada a mais — o highlight já vem de fábrica no Hugo (via Chroma).
