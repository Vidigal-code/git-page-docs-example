# Overview and getting started

Git Page Docs builds a documentation site from the files of a Git repository. You keep the pages in Markdown, inside the project itself. The tool organizes these pages by version and language and publishes the result with GitHub Pages.

The project has two main parts:

- **The `gitpagedocs` CLI**, published on npm as `@gitpagedocs/cli`. It writes the project's `gitpagedocs/` folder, can document the project with AI, publishes the site with GitHub Pages and starts the MCP server.
- **The viewer**, a Next.js site that reads the `gitpagedocs/` folder and presents it. It offers versioned, multilingual documentation, 254 themes, search, AI chat and other features.

This page explains what is generated, what you need to install and how to write and publish your first site.

## What the CLI generates

The CLI writes **data only**: `config.json`, `langs/`, `docs/` and `icon.svg`, inside the `gitpagedocs/` folder. It **never** generates `index.html` or `index.js`. The viewer is what turns this data into pages. It is built by the GitHub Pages workflow or served by the official site.

A site's files have this structure:

```text
gitpagedocs/
├── config.json                      # the site: name, languages, layouts, versions
├── icon.svg
├── langs/                           # interface text in each language (en.json, pt.json, es.json)
└── docs/versions/<version>/
    ├── config.json                  # routes and menu for the version
    └── <language>/...               # the Markdown pages (and other files) for each language
```

The root `config.json` can also be written in other formats. The viewer reads the first file it finds, in this order: `config.json`, `config.js`, `config.ts`, `config.xml`, `config.txt`, `config.ini`.

With the `--layoutconfig` option, the CLI also creates local layouts at the root of the repository, next to `gitpagedocs/`:

```text
gitpagelayouts/
  config.json
  templates/*.json
```

## How the parts fit together

```mermaid
flowchart LR
    accTitle: Git Page Docs flow
    accDescr: The CLI writes the gitpagedocs folder, the push triggers the Pages workflow, which builds the viewer and publishes the site.
    A[gitpagedocs CLI] -->|writes| B[gitpagedocs/ folder<br/>config.json, langs/, docs/, icon.svg]
    A -.->|optional: AI writes the pages| B
    B -->|commit and push| C[repository on GitHub]
    C -->|triggers| D[.github/workflows/gitpagedocs-pages.yml]
    D -->|clones the git-page-docs runtime,<br/>injects gitpagedocs/ and builds| E[site on GitHub Pages]
    C -->|read via address| F[official viewer<br/>vidigal-code.github.io/git-page-docs]
```

The site can be viewed in two ways:

1. **In the official viewer**, at `https://vidigal-code.github.io/git-page-docs/`. It fetches repositories and shows the documentation at `/{owner}/{repo}/`.
2. **On your own GitHub Pages**, built by the workflow that the CLI writes to the repository. The documentation then works without depending on the official domain.

## Prerequisites

| Tool | What for |
| --- | --- |
| **Node.js 22.12 or newer** | Running the published CLI and developing the monorepo. The MCP server and the `@gitpagedocs/tools` package work with Node.js 20+. |
| **npm / npx** | Installing or running the published CLI. |
| **pnpm 10** (`packageManager: pnpm@10.33.2`) | Required only for developing the monorepo. |
| **git** | Committing and pushing during publishing. |
| **GitHub CLI (`gh`)**, optional | Configuring GitHub Pages to be built by GitHub Actions right after the push. |

If you only want to document a project, Node.js and npm are enough.

## Installation

Install the CLI globally. The installed command is `gitpagedocs`:

```bash
npm install -g @gitpagedocs/cli   # installs the `gitpagedocs` command
gitpagedocs                       # writes the site for the current project, asking for what is missing
```

You can also use the CLI without installing it:

```bash
npx @gitpagedocs/cli
```

npm hides what install scripts print. Because of this, `npm install -g` cannot ask the first-run questions. You have two options:

- install with `--foreground-scripts`, to get the questions during installation;
- simply run `gitpagedocs` afterwards, and the questions appear at that point.

To check what the CLI needs on this machine and in this project, use:

```bash
gitpagedocs doctor
```

## Writing your first site

Run the command inside the project folder:

```bash
cd my-project
gitpagedocs
```

In a terminal, the command asks, in English, for everything the command line did not provide:

```text
  Git Page Docs
  by Vidigal-code
  https://github.com/Vidigal-code/git-page-docs

◇  Layout source
│  Official layouts (remote)
◇  GitHub owner (optional):
│  Vidigal-code
◇  GitHub repo (optional):
│  git-page-docs-example
◇  GitHub IA (optional):
│  Anthropic (Claude)
◇  GitHub IA API-KEY (optional):
│  ▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪
◇  GitHub Publish Path (optional):
│  docs
◇  GitHub Publish (optional):
│  Yes
```

- **Suggested answers.** Each question starts with what the CLI already knows, and Enter keeps that value. It uses the clone's `origin`, the layouts the site already has, and the provider and path from the last run.
- **Layout source.** The recommended default is the official layouts, loaded remotely. The alternative is to generate local layouts in the project.
- **AI provider.** If you choose a provider and enter the key, the model writes the project's documentation. If you choose "No AI" or leave the key empty, the CLI writes the **starter site**: sample documentation that shows every type of page the site renders. The key is entered with masked input and is **never saved**.
- **Project that already has documentation.** If the site can already show that documentation, it is kept. The run changes only the links and the layouts.
- **Publish Path.** This is the folder of the published address. With `docs`, the site is at `https://<owner>.github.io/<repo>/docs/`. With the field empty, it is at `https://<owner>.github.io/<repo>/`. The address is shown before the question about publishing.

On the first run, the CLI also asks where to store the `.gitpagedocsconfig` configuration file and whether you want to set the defaults now or later. By default, the file is stored at `~/.gitpagedocs/.gitpagedocsconfig`. To answer these questions again, use:

```bash
gitpagedocs setup
```

### Without questions

Use `-y` (or `--yes` / `--no-interactive`) so that nothing is asked. The same happens without a terminal, for example in CI or in a pipe. In this mode, the CLI uses the options, the configuration and the default values, and writes the starter site:

```bash
gitpagedocs -y --owner your-user --repo your-repository
```

### With local layouts

By default, layouts come from the official repository. This is the best path if you only want to write documentation. To create and maintain your own templates in your repository, use:

```bash
npx @gitpagedocs/cli --layoutconfig
```

## Writing the pages

There are two ways to fill the site with your project's content.

**1. With AI.** The model plans the pages from the project's sources, writes each page in the first language and translates it into the others:

```bash
gitpagedocs ai                 # asks for the provider, languages, what to read and where to write
gitpagedocs document           # writes again with the saved settings
gitpagedocs provider           # lists the 14 supported providers
```

To use AI without a terminal, the CLI reads the key from the provider's environment variable, such as `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`.

**2. By hand.** Edit the Markdown files in `gitpagedocs/docs/versions/<version>/` and the routes and menus in that version's `config.json`.

When writing the site again, the CLI preserves what is yours: the settings in `config.json`, the `langs/*.json` files, the `icon.svg` and the layouts folder. Before replacing existing documentation, it asks.

## Publishing with GitHub Pages

With the repository already on GitHub, a single command writes the site, creates the workflow, commits and pushes, and configures Pages:

```bash
npx @gitpagedocs/cli --push --owner your-user --repo your-repository
```

The site is at `https://your-user.github.io/your-repository/`. Each version also gets its own address, for example `https://your-user.github.io/your-repository/v/0.0.22/?lang=en`.

To serve the site in a subfolder, add `--path`:

```bash
npx @gitpagedocs/cli --push --owner your-user --repo your-repository --path docs
```

In this case, the site is at `https://your-user.github.io/your-repository/docs/`, and the site root redirects there.

During publishing, the CLI does the following:

1. Writes `.github/workflows/gitpagedocs-pages.yml`. The workflow is triggered by the current branch.
2. Commits the documentation folder with the message `docs: publish the documentation site`. Nothing else you have changed or staged goes into this commit.
3. Pushes to `origin`.
4. Configures GitHub Pages to be built by GitHub Actions, using the GitHub CLI (`gh`).

On each push, the workflow clones the official `git-page-docs` runtime, injects your `gitpagedocs/` folder, builds and publishes the result.

**Without `gh` installed**, the command tells you where to choose "GitHub Actions" in the repository's Pages settings. Make that choice and run the workflow again, because the run triggered by the push fails until this option is set.

To publish existing documentation again, use:

```bash
gitpagedocs deploy
```

## Next steps

- **Command line: commands, options and questions**: all commands, options and exit codes.
- **The .gitpagedocsconfig file, key by key**: the CLI's saved settings.
- **Documenting a project with AI**: providers, keys, sources read and limits.
- **Publishing with GitHub Pages**: workflow details and what to do when publishing fails.
- **The gitpagedocs/ folder: config.json, languages, versions and pages**: the full contract of the generated folder.
- **Page content: Markdown, HTML, video, audio and other containers**: everything a page can show.
