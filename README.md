# Git Page Docs documentation

The complete documentation of [Git Page Docs](https://github.com/Vidigal-code/git-page-docs): the command line, its configuration, the site viewer, the MCP server and the code behind them. This repository is also a working example of a documentation site written and published with the `gitpagedocs` command.

[Open the documentation](https://vidigal-code.github.io/git-page-docs-example/docs/) · [Product source](https://github.com/Vidigal-code/git-page-docs) · [Package on npm](https://www.npmjs.com/package/@gitpagedocs/cli)

## Pages

Version 1.0.0, in Portuguese and English:

| Português | English |
| --- | --- |
| [Visão geral e primeiros passos](gitpagedocs/docs/versions/1.0.0/pt/md/overview.md) | [Overview and getting started](gitpagedocs/docs/versions/1.0.0/en/md/overview.md) |
| [Linha de comando: comandos, opções e perguntas](gitpagedocs/docs/versions/1.0.0/pt/md/cli-reference.md) | [Command line: commands, options and prompts](gitpagedocs/docs/versions/1.0.0/en/md/cli-reference.md) |
| [O arquivo .gitpagedocsconfig, chave por chave](gitpagedocs/docs/versions/1.0.0/pt/md/cli-configuration-file.md) | [The .gitpagedocsconfig file, key by key](gitpagedocs/docs/versions/1.0.0/en/md/cli-configuration-file.md) |
| [Documentar um projeto com IA](gitpagedocs/docs/versions/1.0.0/pt/md/ai-documentation.md) | [Documenting a project with AI](gitpagedocs/docs/versions/1.0.0/en/md/ai-documentation.md) |
| [Publicação com GitHub Pages](gitpagedocs/docs/versions/1.0.0/pt/md/github-pages-publishing.md) | [Publishing with GitHub Pages](gitpagedocs/docs/versions/1.0.0/en/md/github-pages-publishing.md) |
| [A pasta gitpagedocs/: config.json, idiomas, versões e páginas](gitpagedocs/docs/versions/1.0.0/pt/md/docs-folder.md) | [The gitpagedocs/ folder: config.json, languages, versions and pages](gitpagedocs/docs/versions/1.0.0/en/md/docs-folder.md) |
| [Conteúdo das páginas: Markdown, HTML, vídeo, áudio e outros contêineres](gitpagedocs/docs/versions/1.0.0/pt/md/page-content.md) | [Page content: Markdown, HTML, video, audio and other containers](gitpagedocs/docs/versions/1.0.0/en/md/page-content.md) |
| [O visualizador do site: busca, navegação, idiomas e senha](gitpagedocs/docs/versions/1.0.0/pt/md/site-viewer.md) | [The site viewer: search, navigation, languages and password](gitpagedocs/docs/versions/1.0.0/en/md/site-viewer.md) |
| [Temas, layouts e fundos animados](gitpagedocs/docs/versions/1.0.0/pt/md/themes-and-layouts.md) | [Themes, layouts and animated backgrounds](gitpagedocs/docs/versions/1.0.0/en/md/themes-and-layouts.md) |
| [Chat de IA no site e console /ai](gitpagedocs/docs/versions/1.0.0/pt/md/site-ai-chat.md) | [AI chat on the site and the /ai console](gitpagedocs/docs/versions/1.0.0/en/md/site-ai-chat.md) |
| [Servidor MCP e suas ferramentas](gitpagedocs/docs/versions/1.0.0/pt/md/mcp-server.md) | [MCP server and its tools](gitpagedocs/docs/versions/1.0.0/en/md/mcp-server.md) |
| [O pacote compartilhado @gitpagedocs/tools](gitpagedocs/docs/versions/1.0.0/pt/md/tools-package.md) | [The shared @gitpagedocs/tools package](gitpagedocs/docs/versions/1.0.0/en/md/tools-package.md) |
| [Arquitetura do monorepo](gitpagedocs/docs/versions/1.0.0/pt/md/architecture.md) | [Monorepo architecture](gitpagedocs/docs/versions/1.0.0/en/md/architecture.md) |
| [Desenvolvimento, testes e publicação de versões](gitpagedocs/docs/versions/1.0.0/pt/md/development-and-release.md) | [Development, testing and release publishing](gitpagedocs/docs/versions/1.0.0/en/md/development-and-release.md) |

## Earlier editions

The version selector of the site keeps them. Each folder also holds the pages in Spanish.

| Version | Files |
| --- | --- |
| [0.0.32](https://vidigal-code.github.io/git-page-docs-example/docs/v/0.0.32/) | [`gitpagedocs/docs/versions/0.0.32`](gitpagedocs/docs/versions/0.0.32) |
| [0.0.24](https://vidigal-code.github.io/git-page-docs-example/docs/v/0.0.24/) | [`gitpagedocs/docs/versions/0.0.24`](gitpagedocs/docs/versions/0.0.24) |
| [0.0.21](https://vidigal-code.github.io/git-page-docs-example/docs/v/0.0.21/) | [`gitpagedocs/docs/versions/0.0.21`](gitpagedocs/docs/versions/0.0.21) |
| [0.0.17](https://vidigal-code.github.io/git-page-docs-example/docs/v/0.0.17/) | [`gitpagedocs/docs/versions/0.0.17`](gitpagedocs/docs/versions/0.0.17) |
| [0.0.8](https://vidigal-code.github.io/git-page-docs-example/docs/v/0.0.8/) | [`gitpagedocs/docs/versions/0.0.8`](gitpagedocs/docs/versions/0.0.8) |

## Repository structure

```text
README.md
.github/workflows/gitpagedocs-pages.yml   builds the site and publishes it with GitHub Pages
gitpagedocs/
  config.json                             settings of the site and the list of its versions
  icon.svg                                icon of the site
  langs/                                  texts of the interface, one file per language
  docs/versions/
    1.0.0/
      config.json                         titles, menus and addresses of the pages
      pt/md/  en/md/                      the pages
    0.0.32/  0.0.24/  0.0.21/  0.0.17/  0.0.8/
```

[gitpagedocs/README.md](gitpagedocs/README.md) explains how to change a page or add one.

## Write the documentation again

The pages were written with `gitpagedocs` from the source of the product, on GitHub. To do it again:

1. Install the command, with Node.js 22.12 or newer:

   ```bash
   npm install --global @gitpagedocs/cli
   ```

2. Describe the project in `.gitpagedocsconfig`. `gitpagedocs config path` shows where the file is:

   ```json
   {
     "projects": [
       {
         "project": "git-page-docs",
         "paths": [
           "https://github.com/Vidigal-code/git-page-docs/tree/main/cli",
           "https://github.com/Vidigal-code/git-page-docs/tree/main/frontend",
           "https://github.com/Vidigal-code/git-page-docs/tree/main/mcp",
           "https://github.com/Vidigal-code/git-page-docs/tree/main/tools",
           "https://github.com/Vidigal-code/git-page-docs/tree/main"
         ],
         "languages": ["pt", "en"],
         "outputDir": "gitpagedocs/config.json"
       }
     ]
   }
   ```

3. In a clone of this repository, run the command and answer its questions, with `docs` as the publish path:

   ```bash
   gitpagedocs --project-name git-page-docs
   ```

The settings of the site, the texts of its interface and the earlier editions stay as they are. The pages that are replaced are copied first to the `backups` folder, next to `.gitpagedocsconfig`.

## Publish a change

A push to `main` publishes the site again: [the workflow](.github/workflows/gitpagedocs-pages.yml) builds it with the current Git Page Docs and serves it at [https://vidigal-code.github.io/git-page-docs-example/docs/](https://vidigal-code.github.io/git-page-docs-example/docs/). The address without `docs/` leads there.

`gitpagedocs deploy --path docs` commits the documentation, writes the workflow and pushes both.
