# Monorepo architecture

Git Page Docs is a single repository (`git-page-docs`) with four packages that work together:

- the **CLI**, which writes the site data;
- the **viewer**, which displays that data;
- the **MCP server**, which offers the same services to AI clients;
- the **shared core**, which holds the business logic used by the other three.

This page is for people who will work on the code. It shows where each part lives, what depends on what, and which path the data takes, from the `gitpagedocs` command to the page open in the browser.

## Folder overview

The repository is a **pnpm + turborepo** monorepo:

```text
git-page-docs/
|-- frontend/     # Next.js 15 viewer (static export)
|-- cli/          # The interactive CLI, published with the `gitpagedocs` bin
|-- mcp/          # Model Context Protocol server (@gitpagedocs/mcp)
|-- tools/        # @gitpagedocs/tools — the ONLY place for shared business logic
|-- gitpagedocs/  # User contract: configuration + versioned documentation (kept stable)
|-- gitpagelayouts/ # Canonical home of layouts: JSON + generated per-layout documentation (layouts:sync)
|-- e2e/          # End-to-end Playwright specs
`-- tsconfig.base.json · turbo.json · pnpm-workspace.yaml · vitest.config.ts
```

| Area | Package | Responsibility |
| --- | --- | --- |
| `frontend/` | `@gitpagedocs/frontend` (private) | Next.js App Router viewer. Displays the versioned, multilingual documentation, the 254 themes, the AI chat drawer and the `/ai` console. It is built from the repository root. |
| `cli/` | `@gitpagedocs/cli`, bin `gitpagedocs` | Interactive CLI (`commander` + `@clack/prompts`). Writes the site to `gitpagedocs/`, documents a project with AI, publishes with GitHub Pages and starts the MCP server. |
| `mcp/` | `@gitpagedocs/mcp` | MCP server (SDK 1.32) with 22 tools and 7 resources. All tools delegate to `tools/`. |
| `tools/` | `@gitpagedocs/tools` | Shared core: AI system with 14 providers, session-only secrets, encrypted browser vault, secret redaction, caches, configuration loader, file system and documentation services. |
| `gitpagedocs/` | — | The user-facing contract: `config.{json,js,ts,xml,txt,ini}` and `docs/versions/**`. No refactoring may break it. |

The division of work follows a simple rule:

- the frontend owns loading and presenting the documentation;
- the CLI owns file creation and command flows;
- the MCP exposes the shared services through its protocol;
- everything used by more than one of these surfaces lives in `tools/`.

## The pnpm workspace

The `pnpm-workspace.yaml` file declares the root and the four packages:

```yaml
packages:
  - "."
  - "frontend"
  - "cli"
  - "tools"
  - "mcp"
```

The root is also a package. Its `package.json` has the following characteristics:

- it is named `gitpagedocs-monorepo` and is private (`"private": true`);
- it pins the package manager with `"packageManager": "pnpm@10.33.2"`;
- it requires `"node": ">=22.12.0"`;
- it repeats the package list in `workspaces`;
- it holds the build, test and release scripts.

Each package declares its own minimum Node.js version:

| Where | Required Node.js |
| --- | --- |
| Monorepo root and published CLI | 22.12 or newer |
| `frontend/` | `>=20.9.0` |
| `mcp/` and `tools/` | 20 or newer |

The root and `frontend/` refer to the packages through the `workspace:*` protocol:

```json
{ "dependencies": { "@gitpagedocs/tools": "workspace:*" } }
```

The block above is from `frontend/package.json`. The root declares `@gitpagedocs/tools` and `@gitpagedocs/mcp` the same way in its `devDependencies`.

At the root, `pnpm.overrides` pins versions of transitive dependencies:

```json
{ "overrides": { "next>postcss": "8.5.23", "next>sharp": "0.35.5", "gray-matter>js-yaml": "3.15.2", "mermaid>katex": "0.18.2" } }
```

## Turborepo tasks

`turbo.json` defines five tasks:

```json
{
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["frontend/.next/**", "!frontend/.next/cache/**", "frontend/out/**", "dist/**"] },
    "lint": {},
    "typecheck": {},
    "test": { "dependsOn": ["^build"] },
    "dev": { "cache": false, "persistent": true }
  }
}
```

What each one does:

- **`build`** first builds the package's workspace dependencies (`^build`). It caches the Next.js outputs (`frontend/.next/**`, excluding the `cache` folder), the static export (`frontend/out/**`) and `dist/**`.
- **`test`** also runs after the dependencies are built.
- **`lint`** and **`typecheck`** do not depend on other tasks.
- **`dev`** never uses the cache and is a persistent process.

The root exposes these tasks through the `turbo:build`, `turbo:lint`, `turbo:typecheck` and `turbo:test` scripts, which run `turbo run <task>`. The scripts without the `turbo:` prefix, such as `build`, `typecheck` and `test`, do the work from the root. Today `turbo:build` and `turbo:test` run nothing, because no package has those scripts. The "Development, testing and releasing versions" page describes each script.

## Shared TypeScript configuration

All packages start from `tsconfig.base.json`:

```json
{ "compilerOptions": { "target": "ES2022", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "resolveJsonModule": true, "isolatedModules": true, "module": "esnext", "moduleResolution": "bundler", "allowJs": false } }
```

`frontend/tsconfig.json` extends this file and maps `@/*` to `./src/*`.

The root `typecheck` script checks the four projects in sequence:

```bash
tsc --noEmit && tsc --noEmit -p frontend/tsconfig.json && tsc --noEmit -p tools/tsconfig.json && tsc --noEmit -p mcp/tsconfig.json
```

## How the packages depend on one another

`@gitpagedocs/tools` sits at the base. The frontend, the CLI and the MCP import from it, and from nowhere else, when they need shared logic. The CLI also starts the MCP server with `gitpagedocs mcp start`.

```mermaid
flowchart TD
  CLI["cli/ · @gitpagedocs/cli<br/>bin gitpagedocs"]
  FE["frontend/ · @gitpagedocs/frontend<br/>Next.js viewer"]
  MCP["mcp/ · @gitpagedocs/mcp<br/>MCP server"]
  TOOLS["tools/ · @gitpagedocs/tools<br/>shared core"]
  DOCS[("gitpagedocs/<br/>user contract")]
  LAYOUTS[("gitpagelayouts/<br/>layouts")]

  CLI -->|imports| TOOLS
  FE -->|"workspace:*"| TOOLS
  MCP -->|delegates all tools| TOOLS
  CLI -.->|"starts (gitpagedocs mcp start)"| MCP
  CLI -->|writes| DOCS
  CLI -->|"writes (--layoutconfig)"| LAYOUTS
  FE -->|reads| DOCS
  FE -->|reads| LAYOUTS
```

### The `@gitpagedocs/tools` core

The `tools/src/index.ts` entry point re-exports the core modules:

| Group | Modules |
| --- | --- |
| Port contracts (types only) | `ports` |
| Cross-cutting core | `errors`, `logger`, `crypto`, `cache`, `security`, `config`, `constants`, `platform`, `i18n` |
| AI system | `ai` |
| Compact configuration format | `config-format` (icons and route defaults) |
| Layout templates | `layouts` |
| Services | `filesystem`, `documentation` |
| Project snippet retrieval | `retrieval` |

Consumers import from the package root or from a subpath. They depend on the port interfaces, never on concrete adapters they do not need.

The browser-safe subpaths let the frontend bundle only what it uses:

```ts
import { verifyDocAccess } from "@gitpagedocs/tools/crypto/web";
import { PROVIDER_CATALOG } from "@gitpagedocs/tools/ai";
import type { AIProvider, AiProviderId, Logger } from "@gitpagedocs/tools/ports";
import type { LanguageBundleMap, LanguageSettings } from "@gitpagedocs/tools/i18n";
```

There is also `@gitpagedocs/tools/security/web`. The viewer expands the compact configuration format with `@gitpagedocs/tools/config-format`. The "The shared @gitpagedocs/tools package" page describes each module.

## Inside the CLI (`cli/`)

### Entry

The `gitpagedocs` bin points to `cli/index.mjs`, which does four things:

1. refuses a Node.js older than the package's minimum;
2. registers the TypeScript loader (`tsx`) in the same process;
3. calls `main()` from `cli/src/main.ts`;
4. returns the result as the exit code.

No second process is started.

```js
const { register } = await import("tsx/esm/api");
register();
const { main } = await import("./src/main.ts");
process.exitCode = await main(process.argv.slice(2));
```

### Core files

- `cli/src/program.ts` declares all commands and options. It is the official inventory: a unit test keeps the documented list identical to it.
- `cli/src/run.ts` runs a command and converts the result into an exit code: `0` completed, `1` error, `130` cancelled by the user.
- `cli/src/flows/` holds the steps the commands share.
- `cli/src/publish/` handles publishing: workflow, commit, push and Pages configuration.
- `cli/src/commands/home.ts` generates the standalone `--home` distribution.

### Injectable context

Every command receives a `CliContext` (`cli/src/context.ts`). This object gathers everything the command touches outside its own code. Each part can be replaced in a test.

| Field | What it represents |
| --- | --- |
| `cwd`, `env`, `homeDir` | The project, the environment and the CLI folder in the user's home |
| `packageDir`, `version` | The folder and version of the installed package |
| `out`, `prompter`, `terminal`, `input` | The output, the prompts, whether there is a person at the terminal and what arrives through a pipe |
| `store` | The `.gitpagedocsconfig` file |
| `secrets` | The secrets of this run, erased when it ends |
| `programs` | `git` and the GitHub CLI, run in the project |
| `fetch`, `now`, `progress` | Network, clock and progress indicator |
| `providers` | The factory for the AI provider adapters |
| `generator` | The generator that writes the starter site |
| `mcp` | The MCP server started over stdio |

The `mayAsk` function decides whether a run can ask questions:

- there must be a terminal;
- `--interactive` turns prompts on even when the configuration turns them off;
- `--no-interactive` or `--yes` turns them off;
- without any of these options, `config.interactive` applies.

### The generator

`cli/generator.mjs` is the generator surface seen by the commands. `generator.d.mts` types this surface. It re-exports pieces from the `builders/`, `contracts/`, `data/` and `runtime/` folders:

| Folder | Exports |
| --- | --- |
| `builders/` | `buildConfigArtifacts`, `buildRootConfig`, `buildLanguageArtifacts`, `buildMdRoute`, `createThemeTemplate`, `resolveRenderingUrl`, `DEFAULT_RENDERING_URL` |
| `contracts/` | `DOC_VERSIONS`, `PACKAGE_VERSION`, `SUPPORTED_LANGUAGES`, `versionDocPath`, `layoutsArtifactPaths` |
| `data/` | `LAYOUTS`, `FALLBACK_LAYOUTS`, `DEFAULT_HIERARCHY` |
| `runtime/` | `writeConfigOnlyOutput` (writes the output), `ensureGitHubPagesWorkflow` (writes the workflow), `normalizeToOutputPath`, `runExecutable`, `runExecutableCapture` |

The content of the generated pages comes from `cli/content/`. The interface texts and the default configuration come from `cli/data/`.

The published package ships only a fixed list of files:

- the entry points;
- `src/`;
- the generator (`builders/`, `content/`, `contracts/`, `data/`, `runtime/`);
- the README.

The Next.js frontend is **not** included in the CLI package.

## Inside the MCP server (`mcp/`)

`createServer` (`mcp/src/server.ts`) builds the server and registers the tool groups and the resources, all on top of a `ServerContext`:

```ts
registerFilesystemTools(server, ctx);
registerAiTools(server, ctx);
registerDocsTools(server, ctx);
registerRetrievalTools(server, ctx);
registerResources(server, ctx);
```

The server presents itself to clients as `gitpagedocs-mcp`, with the version of the published package.

The context is injectable. This way, the integration tests provide a deterministic provider resolution, without accessing the network.

Provider keys are read from the process environment at the moment a call is assembled. The server never stores them. The "MCP server and its tools" page details the tools and resources.

## Inside the viewer (`frontend/`)

The app lives in `frontend/`, but **it is built from the repository root**. The reason is that the documentation loaders find `gitpagedocs/` through `process.cwd()`.

The code follows Feature-Sliced Design:

```text
frontend/src/
|-- app/          # App Router: [[...repo]], /ai, /code-studio, /introduction-guide, /source-viewer, layout, not-found
|-- page-slices/  # page compositions: code-studio, docs-route, introduction-guide, source-viewer
|-- processes/    # docs-loading, docs-routing, site-metadata, ai-chat-settings
|-- widgets/      # docs-shell, ai-chat-drawer, repository-source-browser, search-shell-*, not-found-shell
|-- features/     # ask-ai, ai-console, audio-player, video-playback, docs-access, selectors, …
|-- entities/     # docs (config/content/embed/layouts/theme), source-viewer
`-- shared/       # ui, lib, config, api
```

The root `eslint.config.mjs` checks, with warnings only, the direction of imports:

```mermaid
flowchart LR
  app --> page-slices --> processes --> widgets --> features --> entities --> shared
```

Loading a documentation route is handled in `src/processes/docs-loading/load-docs-route-data.ts`. The `loadDocsRouteData` function does the following:

1. extracts owner, repository and version from the URL path (`parseRepoAndVersion`);
2. loads the data with `loadDocsData`;
3. decides to show the repository search in three cases: when the home is the search, when the requested repository does not use Git Page Docs, or when the configuration has no routes.

The `entities/docs` entity handles loading remote configurations, theme resolution, Markdown, pagination and version links. The configuration loader (`src/entities/docs/api/io/config-loader.ts`) looks for the formats in this order:

```ts
CONFIG_EXTENSIONS = [".json", ".js", ".ts", ".xml", ".txt", ".ini"]  // base gitpagedocs/config
```

## From the CLI to the viewer: the data flow

The CLI **writes only data**: `config.json`, `langs/`, `docs/` and `icon.svg`. Except with `--home`, it never generates `index.html` or `index.js`. All presentation belongs to the viewer, which reads the `gitpagedocs/` folder as a contract.

```mermaid
sequenceDiagram
  participant P as Person / CI
  participant C as CLI (gitpagedocs)
  participant T as @gitpagedocs/tools
  participant D as gitpagedocs/
  participant B as next build frontend
  participant V as Viewer

  P->>C: gitpagedocs [options] or gitpagedocs ai
  C->>T: configuration, AI providers, session secrets
  C->>D: config.json, langs/<lang>.json, icon.svg
  C->>D: docs/versions/<version>/config.json + .md pages
  P->>B: pnpm run build (or the Pages workflow)
  B->>D: reads the configuration and copies media and PDFs to the public assets
  B-->>V: static export in frontend/out/ (GITHUB_ACTIONS=true)
  V->>D: loads config.{json,js,ts,xml,txt,ini}, languages and version
  V->>T: expands the compact format (config-format)
  V-->>P: documentation page
```

### 1. The CLI writes `gitpagedocs/`

- The command without arguments writes the starter site, with the official layouts.
- `gitpagedocs ai` and `gitpagedocs document` write a complete site from what the AI model planned, wrote and translated.
- With `--layoutconfig`, the CLI also writes `gitpagelayouts/` (`config.json` and `templates/*.json`). The site's `config.json` then points to this folder through `layoutsConfigPath` and `layoutsConfigPathTemplates`.

### 2. The build reads `gitpagedocs/`

The root `build` script chains three steps:

```bash
node cli/index.mjs --no-interactive   # generates gitpagedocs/
# copies gitpagedocs/icon.svg to frontend/public/icon.svg
next build frontend
```

During dev and build, Next.js copies the PDFs and the native audio and video files in `gitpagedocs/`, and everything in `downloads` and `home` folders, to the public assets. This copy respects the Pages subpath.

With `GITHUB_ACTIONS=true`, the build turns on `output: "export"` and writes `frontend/out/` with the repository's base path. `GITHUB_REPOSITORY` and `GITHUB_SHA` tell the site which repository and which commit it was built from.

### 3. The viewer displays the site

The viewer loads the configuration and makes three adjustments:

- merges the texts from `langs/<lang>.json` into `site.langmenu` (`localizeConfig`);
- expands `site.icons` and `routeDefaults` from the compact format;
- builds the requested route.

The old flat icon keys are refused with an error screen. A `/{owner}/{repo}/` route loads another repository's `gitpagedocs/` folder over the network.

### 4. Publishing brings both ends together

The `.github/workflows/gitpagedocs-pages.yml` workflow, written by the CLI into a project, runs on GitHub Actions and executes this sequence:

1. clones the official `git-page-docs` runtime;
2. copies the project's `gitpagedocs/` and `gitpagelayouts/` folders into it;
3. installs the dependencies with a frozen lockfile;
4. builds `frontend/` in the Pages environment;
5. moves `frontend/out` to the artifact folder and adds `.nojekyll`;
6. publishes the result.

A repository that contains only documentation therefore does not need the viewer's code. The "Publishing with GitHub Pages" page details this path.

```mermaid
flowchart LR
  subgraph User project
    G1[("gitpagedocs/")]
    L1[("gitpagelayouts/")]
    W["gitpagedocs-pages.yml"]
  end
  subgraph GitHub Actions
    R["clone of the git-page-docs runtime"]
    BLD["build of frontend/"]
    OUT["frontend/out + .nojekyll"]
  end
  W --> R
  G1 --> R
  L1 --> R
  R --> BLD --> OUT --> PAGES["GitHub Pages"]
```

## Sources of truth and generated artifacts

Several files in the repository are generated. Edits must always be made at the source:

| What you want to change | Where to edit | How to regenerate |
| --- | --- | --- |
| Interface texts (`langmenu`) and default configuration | `cli/data/` | `pnpm run baseline:create`, then copy `gitpagedocs/` to `tools/gitpagedocs/` |
| Markdown pages in `gitpagedocs/docs/versions/<version>/` | `cli/content/docs-{en,pt,es}.mjs` | `pnpm run baseline:create` |
| Managed regions of README, CONTRIBUTING and SECURITY | `tools/src/documentation/sections.ts` | `node cli/index.mjs docs` |
| Layout catalog | `gitpagelayouts/source/` (`config.json`, `base.json`, `layouts/<family>.json`) | `pnpm run layouts:sync` |

`layouts:sync` regenerates the following files:

- `gitpagelayouts/config.json`, the index that every site reads (it must not be edited by hand);
- `gitpagelayouts/templates/`;
- the per-layout guides in `gitpagelayouts/docs/`;
- the catalog README;
- the animated presets bundled in the CLI.

## Credentials across the surfaces

None of the three surfaces writes API keys to disk. Each one resolves the key in its own way:

| Surface | How the key arrives and where it stays |
| --- | --- |
| Site | A local password derives an AES-256-GCM key. The vault stays encrypted in the page's memory or, with `site.aiChatEraseOnLock: false`, in the tab's `sessionStorage`. |
| CLI | The key is requested through a masked prompt or read from the provider's environment variable. It stays sealed in memory during the run and is erased at the end. |
| MCP | The key is read from the process environment on every call and is never stored. |

All three use the same AI core from `@gitpagedocs/tools`. In all three cases, the key goes in a request header, never in the URL.

## Compatibility

Official versions start at `0.0.1`. Configurations and data from that version onward must remain compatible, which is why the `gitpagedocs/` folder is treated as a stable contract. Earlier formats (the 1.1.x line) are not supported.

The smoke harness with a byte baseline protects this contract on every change. The "Development, testing and releasing versions" page describes how it works.
