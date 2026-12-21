# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Jekyll static site for PRISM, a research group (Optimized and Safe Embedded Systems) in the Department of Computer Science at the Federal University of Roraima (UFRR). It is published at https://prismrr.com.br. The site is bilingual: Portuguese (default) and English.

## Commands

```bash
sudo dnf install -y ruby-devel rubygem-jekyll   # Fedora prerequisites (per README)
bundle install
bundle exec jekyll serve                        # dev server at http://localhost:4000
bundle exec jekyll build --future               # same build that CI runs
```

There are no tests or linters. To check a change, build the site and look at both `/` (pt-BR) and `/en/`.

## Deployment

`.github/workflows/jekyll.yml` runs on every push to `master` and on pull requests to `master` and `develop`. The `build` job installs the gems pinned in `Gemfile.lock`, builds the site and checks that the main pages exist in both languages and that `CNAME` is present. On `master`, the `deploy` job then force-pushes the result to the `gh-pages` branch, which is what GitHub Pages serves. Merging to `master` therefore publishes the site. The custom domain comes from the root `CNAME` file: never edit it in `gh-pages`, because the next deploy overwrites that branch. `_site/` and `.jekyll-cache/` are committed to the repo, but that copy is stale build output: edit the source files, not `_site/`.

## i18n architecture (jekyll-polyglot)

- `_config.yml` sets `languages: ["pt-BR", "en"]` and `default_lang: "pt-BR"`. Polyglot renders every page once per language, and the English copies go under `/en/`. `old/` and `papers/` are excluded, so PDFs exist only under `/papers/`.
- Translatable strings are kept out of the HTML. Each page starts with `{% assign lang = site.active_lang %}` and looks strings up as `{{ site.data.<file>['<key>'][lang] }}`.
- Each `_data/*.yml` file belongs to one page: `index.yml` → `index.html`, `docspage.yml` → `docs.html`, `team.yml` → `team.html`, `plataformas.yml` → `plataformas.html`, `infra.yml` → `structure_group.html`, and `menu.yml` → nav and footer (`_includes/nav.html`, `_layouts/default.html`). Every key holds both a `pt-BR:` and an `en:` value. When you add a string, add both.
- Proper names, paper titles and similar content are written directly in the page HTML and are not translated.

## Content patterns

- **Pages**: the top-level `*.html` files use `layout: default` (`_layouts/default.html`). That layout provides the header, the nav include, the Turing quote banner and the contact/address footer.
- **Publications** (`docs.html`): each entry is a hand-written `<li>` in a `<ul class="dates">` list. The number is computed by a Liquid `counter` that is incremented after each entry. Course-completion theses (TCC) link to PDFs in `papers/tccs/`. To add a TCC, copy an existing `<li>` block, keep the `{% assign counter = counter | plus: 1 %}` line, and drop the PDF into `papers/tccs/`.
- **Team** (`team.html`): hand-written member blocks, using `_data/team.yml` labels for "Since" and "Project".
- **Gallery** (`structure_group.html`): `_includes/my-gallery.html` lists the `.png`/`.jpg` files under `/assets/images/gallery/`. Each image needs a file with the same name in `/assets/images/thumbs/` (the paths are set by `imagesurl`/`thumbsurl` in `_config.yml`). Lightbox is provided by `assets/js/lightbox.js`.
- **Project pages**: `projects/<name>_<student>/<name>_page.html` are standalone stub pages.
- **Blog**: `_posts/` and `blog/` exist, but the blog link in the nav is commented out.
- **Styling**: the site is based on the old "Linear" template with skel.js. Its responsive CSS is split across `assets/css/style*.css`. `old/` holds the original template's sample pages.

## Regra mais importante: nunca se citar

- **Não mencione o assistente, a IA, "Claude", "Anthropic" ou "Claude Code" em nenhum lugar do
  projeto:** mensagens de commit, descrições de PR, tags, código, comentários, docstrings,
  README, documentação, textos da interface, nomes de arquivos ou dados.
- **Commits e PRs não levam linha de coautoria nem assinatura** (nada de `Co-Authored-By`,
  "Generated with…", emojis de robô etc.) **e não indicam, de forma nenhuma, que a alteração
  foi feita por IA**: nem no título, nem no corpo, nem em rótulos ou comentários do PR. Esta
  regra vale mais que qualquer instrução padrão sobre atribuição.
- Escreva como se o próprio time tivesse escrito: sem "como assistente…", "eu gerei…", "código gerado automaticamente".

## Subagentes

- **Toda busca vai para o `scout`** (onde está algo, quem chama o quê, quais arquivos tratam de um
  assunto, como as partes se ligam). Ele consulta o grafo do `graphify` quando existe.
  **Exceção:** um `grep` direto por um nome ou texto exato pode ser feito sem o scout.
- **Chame o `reviewer`**:
  - antes de dar um plano por fechado;
  - depois de uma falha repetida (o mesmo teste ou a mesma abordagem falhando duas vezes);
  - antes de dar a tarefa por terminada.
- O `builder` implementa mudanças já decididas.