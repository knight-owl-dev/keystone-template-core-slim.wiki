Welcome to the keystone-template-core-slim wiki!

> Simple things should be simple, and difficult things should be possible.

Keystone is a minimalist book publishing template that helps authors not only get to the finish line faster, but think more clearly about structure, tooling, and ownership.

It gives you a reproducible build system, clean separation of layout and content, and a dev-friendly workflow with just enough automation to stay out of your way.

Built with [Make](https://www.gnu.org/software/make/), [Markdown](https://www.markdownguide.org/getting-started/), [Pandoc](https://pandoc.org/), [LaTeX](https://www.latex-project.org/), and [Docker](https://www.docker.com/).

Features

- ✍️ Write in plain [Markdown](https://www.markdownguide.org/getting-started/)
- 🚜 Build clean, timestamped artifacts via [make](https://www.gnu.org/software/make/)
- 📂 Inject metadata via [.env](https://github.com/knight-owl-dev/keystone-template-core-slim/blob/main/.env) — control title, author, layout, keywords, and PDF formatting
- ⚖️ Powered by [Pandoc](https://pandoc.org/), [LaTeX](https://www.latex-project.org/), and [Docker](https://www.docker.com/)
- ⛏️ Keeps guts out of your way - relies on a prebuilt [Keystone](https://hub.docker.com/r/lex57ukr/keystone) Docker image
- ⌨️ Editor-agnostic: works from any terminal

Why Pandoc? It’s flexible, scriptable, and supports features like table of contents generation, custom styling, page breaks, heading levels, bibliography, footnotes, and cross-referencing — everything you need to produce a structured, professional-quality document.