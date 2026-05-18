# lpglinard.github.io

Página pessoal de Lucas Linard — site estático bilíngue (PT/EN) construído com Jekyll e publicado via GitHub Pages.

## Estrutura

```
.
├── _config.yml           # configuração Jekyll
├── _data/
│   ├── i18n.yml          # strings PT/EN (nav, UI)
│   └── projects.yml      # lista de projetos exibidos em /projetos/ e /en/projects/
├── _includes/            # head, header, footer
├── _layouts/             # default, page, post, home
├── _posts/               # posts (PT e EN, separados por front matter `lang`)
├── _sass/                # SCSS modular (base, layout, components, syntax)
├── assets/css/style.scss # entrypoint do CSS
├── index.md              # home PT
├── sobre.md              # /sobre/
├── projetos.md           # /projetos/
├── contato.md            # /contato/
├── blog.html             # /blog/
└── en/                   # versão em inglês
    ├── index.md
    ├── about.md
    ├── projects.md
    ├── contact.md
    └── blog.html
```

## Rodando localmente

Requer Ruby 3.x e Bundler.

```bash
bundle install
bundle exec jekyll serve --livereload
```

O site fica disponível em `http://localhost:4000`.

## Publicação

O deploy é automático via GitHub Actions (`.github/workflows/jekyll-gh-pages.yml`) a cada push em `main`.

## Como adicionar conteúdo

**Novo post (PT):**
Crie `_posts/AAAA-MM-DD-titulo.md` com front matter:
```yaml
---
title: "Título"
date: 2026-05-17 12:00:00 -0300
lang: pt
tags: [tag1, tag2]
---
```

**Novo post (EN):**
Mesma pasta `_posts/`, com `lang: en` e `permalink: /en/blog/AAAA/MM/DD/titulo/`.

**Novo projeto:** edite `_data/projects.yml`.

**Trocar textos da navegação:** edite `_data/i18n.yml`.
