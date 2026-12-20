# Development, testing and release publishing

This page is for people who work on the Git Page Docs code. It covers the path a change takes until it is published:

1. set up the environment;
2. run the viewer and the CLI from the checkout;
3. verify the change with types, lint, unit tests, end-to-end tests and smoke tests;
4. pass continuous integration;
5. publish the packages to npm.

The layout of the `frontend/`, `cli/`, `tools/` and `mcp/` folders is described in **Monorepo architecture**. This page covers only the working tools.

## Setting up the environment

The repository is a pnpm + turbo monorepo. It has four workspaces:

| Workspace | Contents |
| --- | --- |
| `frontend/` | Next.js viewer |
| `cli/` | Published package `@gitpagedocs/cli`, which provides the `gitpagedocs` command |
| `tools/` | Shared core `@gitpagedocs/tools` |
| `mcp/` | Server `@gitpagedocs/mcp` |

Requirements:

- **Node.js 22.12.0 or newer**. This is the value of `engines.node` at the root and in `cli/package.json`. Continuous integration uses Node 24.
- **pnpm 10.33.2**. This is the version declared in `packageManager`.

```bash
git clone https://github.com/Vidigal-code/git-page-docs.git
cd git-page-docs
pnpm install
```

The root `package.json` pins some transitive dependencies with `pnpm.overrides`: `next>postcss`, `next>sharp`, `gray-matter>js-yaml` and `mermaid>katex`. Keep these entries when updating dependencies.

## Monorepo scripts

All scripts live in the root `package.json` and run with `pnpm run <script>`.

### Running and building

| Script | What it does |
| --- | --- |
| `dev` | Starts `next dev frontend` with `GITPAGEDOCS_REPOSITORY_SEARCH=true`, that is, with repository search. Beforehand, `predev` copies `gitpagedocs/icon.svg` to `frontend/public/icon.svg`. |
| `dev:e2e` | Runs `predev` and starts the development server with `GITPAGEDOCS_REPOSITORY_SEARCH=false`, which shows the local documentation. |
| `dev:e2e:guide` | Runs `predev` and starts the server in search mode, with `GITPAGEDOCS_DIST_DIR=.next-guide`. Playwright uses this server for the introduction guide. |
| `clean` | Deletes `frontend/.next`. |
| `build` | Runs `node cli/index.mjs --no-interactive` to create what the repository's site lacks, copies `icon.svg` and runs `next build frontend`. The Pages export also needs its own build environment. |
| `start` | Runs `build` (through `prestart`) and then `next start frontend` with repository search turned on, at `http://localhost:3000/git-page-docs/`. |
| `gitpagedocs` | Runs the CLI from the checkout: `node cli/index.mjs`. |
| `gitpagedocs:home` | Runs the CLI with `--home`. |
| `layouts:sync` | Merges the sources in `gitpagelayouts/source/` into `gitpagelayouts/config.json`, generates `templates/` and the documentation of `gitpagelayouts/`, and compiles the presets into the CLI. Details are in **Themes, layouts and animated backgrounds**. |

To pass options to the checkout's CLI, write them after the name of the script, without `--`:

```bash
pnpm run gitpagedocs doctor
pnpm run gitpagedocs config keys
```

The MCP server can also be started from the checkout:

```bash
node --import tsx mcp/src/bin.ts
```

### Verifying

| Script | What it does |
| --- | --- |
| `typecheck` | Runs `tsc --noEmit` at the root and in `frontend/`, `tools/` and `mcp/`, each with its own `tsconfig.json`. |
| `typecheck:strict-unused` | Runs `tsc --noEmit --noUnusedLocals --noUnusedParameters`, which flags unused variables and parameters. |
| `lint` | Runs `eslint .` on the whole project. |
| `lint:src` | Runs ESLint only on `frontend/src/**/*.{ts,tsx}`. |
| `test:unit` | Runs `vitest run`. |
| `test:cov` | Runs `vitest run --coverage`. |
| `test:e2e` | Runs `playwright test`. |
| `test:ci` | Runs the eight smoke tests, without the baseline check. |
| `smoke:all` | Runs the eight smoke tests and then `baseline:check`. |
| `test` | Same as `smoke:all`. |
| `baseline:create` | Writes a new baseline snapshot and regenerates the viewer baselines. |
| `baseline:check` | Compares the generated artifacts against the snapshot. |
| `baseline:site` | Regenerates only the viewer baselines. |
| `turbo:build`, `turbo:lint`, `turbo:typecheck`, `turbo:test` | Run `turbo run <task>` across the workspaces. |
| `publish:all` | Publishes the workspaces to npm. See the section on publishing. |

## Lint rules

The configuration lives in `eslint.config.mjs`. It extends `next/core-web-vitals`, with `rootDir` set to `frontend/`.

Lint ignores generated output:

- `node_modules`, `.next`, `.next-guide` and `.next-validation-*`;
- `out`, `coverage`, `.scannerwork` and `*.tsbuildinfo`.

The `no-restricted-imports` rules produce warnings and protect the boundaries between modules.

In `frontend/src`, each layer may only import from the layers below it and through each slice's public API (`@/<layer>/<slice>`). Deep imports such as `@/widgets/x/y` are forbidden.

| Layer | What it may not import |
| --- | --- |
| `app` | Deep imports of any slice |
| `page-slices` | `app` and deep imports |
| `processes` | `app`, `page-slices` and deep imports, except `@/entities/*/server` |
| `widgets` | `app`, `page-slices`, `processes`, and entities or features by deep path |
| `features` | Everything above `entities`, and entities by deep path |
| `entities` | Higher layers |
| `shared` | Any other layer |

In the CLI:

- the modules in `cli/src/{ai,config,info,logging,publish,site,ui,update}` may not depend on `commands`, `flows`, `program`, `run` or `main`;
- `cli/src/flows` may not depend on a command, nor on `program`, `run` or `main`.

In the smoke tests, the scripts in `tools/smoke/` must use the stable contracts in `cli/contracts`. They must not import `cli/src`, `cli/data`, `cli/builders` or `cli/runtime`.

## Unit and integration tests with Vitest

Vitest runs the `*.test.ts` and `*.test.tsx` files from four folders:

- `tools/tests/`
- `mcp/tests/`
- `cli/tests/`
- `frontend/tests/`

```bash
pnpm run test:unit   # all tests
pnpm run test:cov    # with coverage
```

Configuration in `vitest.config.ts`:

| Setting | Value | Reason |
| --- | --- | --- |
| `environment` | `node` | Default environment. Tests that render use jsdom and Testing Library. |
| `maxWorkers` | the smaller of 8 and the number of cores | The jsdom suites are CPU-heavy. One worker per core on a large machine exceeds the timeout. |
| `testTimeout` | `20_000` ms | Suites that render the documentation shell or run git take seconds. |
| `oxc.jsx` | `runtime: "automatic"`, `importSource: "react"` | The `tsconfig` keeps `jsx: "preserve"` for Next.js, and Vitest needs a real JSX transform. |
| `@` alias | `frontend/src` | It is the same alias the viewer uses. |

### Coverage

Coverage uses the `v8` provider with the `text-summary` report.

- **Measured:** `tools/src/**/*.ts`, `cli/**/*.{ts,mts,mjs}`, `frontend/src/**/*.ts` and `mcp/src/**/*.ts`.
- **Excluded:** the `index.ts` files in `tools/src`, the type contracts in `tools/src/ports/`, the tests themselves, `.d.ts` files, `cli/tests/` and `cli/node_modules/`.

Only the shared core has a mandatory floor. If `tools/src/**/*.ts` falls below these values, the command fails:

```json
{ "lines": 80, "functions": 80, "statements": 80, "branches": 70 }
```

Interface components (`.tsx`) are not part of coverage. Playwright tests them.

### CLI test tools

The CLI tests run the real commands. Whatever the command uses from outside is replaced by stand-ins that record everything that happens. These stand-ins live in `cli/tests/support/`:

| Module | Replaces | What it is for |
| --- | --- | --- |
| `test-context.ts` | the CLI context | `testContext(scene)` sets up a project in a temporary folder (`my-project`) with its own `.gitpagedocs` folder. To do this, it points `GITPAGEDOCS_CONFIG_DIR` at it. `run(context, ...args)` runs the arguments as if they were typed after `gitpagedocs`. |
| `scripted-prompter.ts` | terminal questions | `ScriptedPrompter` answers each question by the start of its text. A question with no expected answer fails the test. `inTurn(...)` gives different answers to the same question, in sequence. |
| `scripted-provider.ts` | an AI provider | `ScriptedProvider` answers based on words in the system prompt and records the requests (`requests`) and the settings used (`configs`). |
| `scripted-model.ts` | a model | `ScriptedModel` does the same at the `CompletionRequest` level. |
| `fake-web.ts` | the network | `FakeWeb` answers each address from a table. Addresses outside the table get 404. `networkFailure()` simulates a `fetch` failure. |
| `recorded-programs.ts` | git and GitHub CLI | `RecordedPrograms` records each command run. `changes` lists only those that modify something: `init`, `add`, `commit`, `push` and `api`. |
| `memory-output.ts` | the output | `MemoryOutput` keeps what was written in `text` (standard output), `notices` (error output) and `screen` (both, in the order they appear). |
| `scripted-input.ts` | keyboard and pipe | `ScriptedInput` supplies the piped text and the typed lines. `CTRL_C` simulates a Ctrl+C. |
| `temp-folder.ts` | the file system | `tempFolder()` creates a folder deleted at the end of the test. `writeFiles`, `readJson` and `readText` read and write in it. |
| `documented-site.ts` | sample data | `siteTarget()` and `documentation()` provide a site and a two-page documentation, in `pt` and `en`. |

By default, `testContext` simulates a terminal with a person at it (`terminal: true`) and uses version `9.9.9` and the date `2026-12-19T12:00:00.000Z`. In place of git, it uses `noRepository()`: a folder that is not a git repository. The initial site generator is also replaced by a small version that writes only `config.json` and the configuration of the newest version.

A test in this style looks like this (adjust the import path to the test's folder):

```ts
import { expect, it } from "vitest";
import { run, testContext } from "./support/test-context";

it("lists the configuration keys", async () => {
  const context = await testContext({ terminal: false });
  await run(context, "config", "keys");
  expect(context.out.text).toContain("config.ai.timeout");
  expect(context.programs.changes).toEqual([]);
});
```

## End-to-end tests with Playwright

The tests in `e2e/` check the viewer in a browser. Each spec runs in a desktop configuration and a mobile one, which also checks that the page does not overflow horizontally.

```bash
pnpm exec cross-env PORT=3100 pnpm run test:e2e
```

`PORT` sets the port of the first server (default `3000`). The second server uses `PORT + 1`. The command above uses ports 3100 and 3101.

### The two servers

`playwright.config.ts` starts two `next dev` servers:

1. **Documentation server**, on port `PORT`. It runs with `GITPAGEDOCS_REPOSITORY_SEARCH=false`, in a fixture folder prepared by `e2e/fixtures/repository-links-config`.
2. **Guide server**, on port `PORT + 1`. It is started with `pnpm dev:e2e:guide`, in repository search mode, because the introduction guide only exists in those builds. Playwright waits for the `/introduction-guide/` route to respond, and that wait already compiles the route before the first test.

Both servers run with an empty `GITPAGEDOCS_BASE_PATH`. That way, a local `GITPAGEDOCS_PATH` does not mount the app under a subpath. Each server has up to 360 seconds to start: on a fresh checkout, each one compiles separately, and the guide route has taken about five minutes. Outside CI, a server that is already running is reused (`reuseExistingServer`).

### Projects

| Project | Device | Specs |
| --- | --- | --- |
| `desktop` | Desktop Chrome | All, except the guide ones |
| `mobile` | Pixel 5 | All, except the guide ones and those tagged `@pointer` |
| `guide-desktop` | Desktop Chrome | Guide specs, on the guide server |
| `guide-mobile` | Pixel 5 | Guide specs, on the guide server |

The guide specs are those whose names match:

- `introduction-guide`, `introduction-guide-numerals` and `introduction-guide-video`;
- `code-studio`;
- `search-shell-mobile-controls`;
- `markdown-source-preview` and `markdown-diagrams-source`;
- `source-viewer-large-file`;
- `theme-background-performance`.

For a new spec to run on the guide server, add its name to that list in `GUIDE_SPEC`.

Mouse and mouse-wheel tests must carry the `@pointer` tag in their title, because a touch device has neither.

Other settings:

- one worker, no parallelism (`fullyParallel: false`);
- 60 seconds per test;
- one retry (`retries: 1`), which absorbs the development server's first compilation;
- trace recorded on retry (`trace: "on-first-retry"`).

The Playwright tests **do not run in continuous integration**. On the runners, `next dev` does not start in time within the `webServer` wait, because the cold compilation of the `[[...repo]]` route is large, and the job would be flaky. Run them locally before opening a pull request that touches the interface.

## Smoke tests

The smoke tests are a regression barrier for the CLI, the contracts, the core and the MCP. None of them uses the network or API keys.

```bash
pnpm run smoke:all   # the eight smoke tests and the baseline check
pnpm run test:ci     # the eight smoke tests, as in CI
```

| Script | File | What it checks |
| --- | --- | --- |
| `smoke:cli` | `tools/smoke/cli-smoke.mjs` | Rewrites the repository's site and checks the artifacts (details below). |
| `smoke:commands` | `tools/smoke/cli-commands-smoke.mjs` | Runs, as a real process, every command that does not ask questions, does not publish and does not use the network, except `docs` and `config language(s)`, and checks the output (details below). |
| `smoke:flags` | `tools/smoke/flag-contract.mjs` | Checks the options and commands contract of `--help` and the refusals (details below). |
| `smoke:core` | `tools/smoke/core-selftest.ts` | Cryptography (SHA-256 vector of `"abc"`, encrypt and decrypt, wrong password), encrypted vault, secret masking in the logger and cache expiry. |
| `smoke:ai` | `tools/smoke/ai-selftest.ts` | The 14 catalog providers, the factory, the model registry (Anthropic default: `claude-opus-5-5`), streaming for each family with a fake `fetch`, and the authentication headers. |
| `smoke:secweb` | `tools/smoke/security-web-selftest.ts` | `WebCryptoService`, the vault over a fake Web Storage and the mapping of old providers (`claude` → `anthropic`). |
| `smoke:mcp` | `mcp/smoke/mcp-selftest.ts` | Self-test of the MCP server. |
| `smoke:docs` | `tools/smoke/docs-selftest.ts` | The managed-region marker, `DocUpdater` in a temporary folder, the deterministic sections and the routes and menus contract of the generated version. |

Details of the first three:

- **`smoke:cli`** checks that `gitpagedocs/config.json` and `icon.svg` exist, that `site.languages` enables `en`, `pt` and `es` in that order, and that each language file has at least 100 keys in `langmenu` and the sections `notFound`, `navigation` and `footer`. For each version, it checks `routesMd`, `routesHtml` and `routesPdf`, and that the guide PDF starts with `%PDF-`.
- **`smoke:commands`** runs `version`, `doctor`, `provider`, `models` and `info`, and the cycle `config set`, `get`, `show --json` and `clear`. It also checks the no-terminal refusals of `chat` and `password`. The commands that ask questions or publish (`ai`, `chat`, `password`, `deploy`, `pages`, `update`, `mcp`) are covered by the CLI's Vitest tests.
- **`smoke:flags`** checks that `--help` lists every option and command. Removed options, such as `--build`, `--serve`, `--full`, `--ai`, `--pages-actions`, `--user`, `init` and `providers`, must be refused by name, with exit code 1.

The smoke tests that run the `gitpagedocs` command use `isolatedCli()`, from `tools/smoke/_cli-process.mjs`. It creates one temporary folder for the configuration (`GITPAGEDOCS_CONFIG_DIR`) and another for the project, sets `CI=true` and deletes both at the end. That way, the smoke tests never touch the `.gitpagedocsconfig` of whoever runs them.

The output has one line per check, `ok` or `FAIL`. Any failure ends the process with code 1:

```text
[smoke:commands] the configuration file
  ok   config prints the defaults while there is no file
  ok   config path prints where the file is
...
[smoke:commands] OK - the commands of the CLI answer as documented.
```

## The baseline of generated artifacts

The baseline flags any unintended change in what the CLI generates. The snapshot lives in `tools/smoke/baseline.snapshot.json` and stores the SHA-256 hash of these files:

- `gitpagedocs/config.json`;
- `gitpagedocs/langs/en.json`, `pt.json` and `es.json`;
- `gitpagedocs/docs/versions/<version>/config.json`, for each version in `DOC_VERSIONS` (`cli/contracts/doc-versions.mjs`), from `0.0.59` to `0.0.9`.

```mermaid
flowchart LR
  check[pnpm run baseline:check] --> write[Rewrites the repository site]
  write --> hash[Computes the SHA-256 of each target]
  hash --> compare{Same as snapshot?}
  compare -- yes --> ok[OK - generated artifacts match baseline snapshot]
  compare -- no --> fail[Lists file, expected and current hash; exit code 1]
```

When a file diverges, `baseline:check` shows both hashes:

```text
[baseline:check] Regression detected in generated artifacts:
- gitpagedocs/config.json
  expected: <snapshot hash>
  current : <new hash>
```

If the change was intentional (a new key, a translated text, a new documentation version), write a new baseline and commit it together with the change:

```bash
pnpm run baseline:create
```

`baseline:create` does two things:

1. rewrites the site and writes the new snapshot;
2. runs `tools/gen-site-baseline.mjs`.

That second script generates two files for the viewer:

- `frontend/src/shared/config/site-baseline.json`, with the `site` section and the `langmenu`;
- `frontend/src/shared/config/translations-baseline.json`, with the `translations` section.

The viewer merges these baselines underneath any loaded configuration. That way, an old `config.json`, without the new `site` fields, without the `langs/` folder or without `translations`, inherits the current version's values. `site.languages` and `site.supportedLanguages` are left out on purpose, so as not to re-enable a language that a site turned off. Run `pnpm run baseline:site` whenever `gitpagedocs/` changes and only the viewer baselines need updating.

## Continuous integration

The `.github/workflows/ci.yml` workflow runs in three situations:

- on every push to `main` and `dev`;
- on every pull request;
- manually, through `workflow_dispatch`.

It has a single job, `verify`, on `ubuntu-latest`, with Node 24 and pnpm caching:

```bash
pnpm install --frozen-lockfile
pnpm run typecheck    # frontend, tools and mcp
pnpm run lint
pnpm run test:cov     # Vitest with the tools/src coverage floor
pnpm run test:ci      # the eight smoke tests
pnpm run build        # with GITPAGEDOCS_REPOSITORY_SEARCH=false
```

Reproduce the same sequence locally before opening a pull request. Add `pnpm run baseline:check`, which CI does not run, and the Playwright tests if the change touches the interface.

## Publishing to npm

Three packages are published: `@gitpagedocs/tools`, `@gitpagedocs/mcp` and `@gitpagedocs/cli`. They all share the same version: in 0.0.59, the root and `cli/package.json` are at `0.0.59`, and the CLI depends on `@gitpagedocs/tools` and `@gitpagedocs/mcp` at `^0.0.59`.

```mermaid
flowchart TD
  push([Push to main]) --> read[Reads the version from cli/package.json]
  read --> view{"@gitpagedocs/cli@version already in the registry?"}
  view -- yes --> skip[Nothing to publish]
  view -- no --> token{NPM_TOKEN configured?}
  token -- no --> error[Error with the token instructions]
  token -- yes --> install[pnpm install --frozen-lockfile]
  install --> types[pnpm run typecheck]
  types --> tests[pnpm run test:ci]
  tests --> stage["npm stage publish --access public<br/>in tools, mcp and cli"]
  stage --> approve([A maintainer approves on npmjs.com: version published])
```

### The `npm-publish.yml` workflow

The `.github/workflows/npm-publish.yml` workflow runs on every push to `main` and manually. Concurrent runs queue in the `npm-publish` group.

The workflow only sends the packages when the version in `cli/package.json` is not yet in the registry. It performs this check with `npm view "@gitpagedocs/cli@${VERSION}" version`. A push that does not change the version sends nothing. The site on GitHub Pages is republished anyway, by the `gitpagedocs-pages.yml` workflow.

After installation, the type check and `test:ci`, the workflow stages `tools`, `mcp` and `cli` on npm, in that order, with `npm stage publish --access public`. A package that is already in the registry, or already waits for approval, is left as it is.

A staged version cannot be installed yet. It is published when a maintainer approves it on npmjs.com, in the **Staged Packages** tab of the account settings, with two-factor authentication.

### The `NPM_TOKEN` secret

Publishing needs the `NPM_TOKEN` repository secret. Without it, the job stops and explains how to create it:

1. On npmjs.com, open your profile picture and go to **Access Tokens** › **Generate New Token**.
2. Create a granular token with the **Read and write (stage only)** permission for the `@gitpagedocs` packages.
3. On GitHub, add the token under **Settings** › **Secrets and variables** › **Actions** › **New repository secret**, with the name `NPM_TOKEN`.

This token expires. When it does, generate a new one and update the secret.

### Releasing a version

1. Update the version of the workspaces, the dependencies between them, `cli/contracts/doc-versions.mjs` and the lockfile.
2. Record the version in `CHANGELOG.md`, in the format `## 0.0.59 - 2026-12-20 - title`.
3. Run `pnpm run baseline:create` and copy `gitpagedocs/` into `tools/gitpagedocs/`.
4. Run the full verification: `typecheck`, `lint`, `test:cov` and `smoke:all`.
5. Push to `main`. The workflow stages the three packages.
6. Approve the three on npmjs.com, in the **Staged Packages** tab of the account settings.

From a machine with npm access, the packages can also be published directly:

```bash
pnpm run publish:all
```

### Deprecating versions

The manual `.github/workflows/npm-deprecate.yml` workflow marks already published versions of `@gitpagedocs/tools`, `@gitpagedocs/mcp` and `@gitpagedocs/cli` as deprecated. It uses the same `NPM_TOKEN` and takes two inputs:

| Input | Required | Contents |
| --- | --- | --- |
| `versions` | yes | Comma-separated versions, for example `1.1.70,1.1.71` |
| `message` | no | Deprecation message. The default is `Superseded by the 0.0.1 stable line. Install the latest @gitpagedocs/cli.` |

For each package and each version, the workflow runs `npm deprecate`. Versions that do not exist in the registry are skipped.

Unlike `unpublish`, deprecation keeps the versions installable and can be undone: run the workflow again with an empty message.
