# Publishing with GitHub Pages

Git Page Docs only writes data: `config.json`, `langs/`, `docs/` and `icon.svg`. The site that shows this data is assembled by GitHub Actions from the viewer's code and served by GitHub Pages.

Publishing with the CLI does four things:

1. writes the `.github/workflows/gitpagedocs-pages.yml` workflow;
2. commits that workflow together with the documentation folder;
3. pushes the branch;
4. sets up the repository's GitHub Pages to be built by GitHub Actions.

From then on, every push to the published branch rebuilds the site.

This page also describes the other way to distribute the site: the standalone static folder generated with `--home`.

## Commands that publish

| Command | What it does |
| --- | --- |
| `gitpagedocs --push --owner <o> --repo <r> [--path <folder>]` | Writes the site and publishes it without asking whether to publish. |
| `gitpagedocs` (in a terminal) | Before writing the site, and only with the repository known, asks `GitHub Publish Path (optional):` and `GitHub Publish (optional):`. The default answer is not to publish. |
| `gitpagedocs deploy` · `gitpagedocs pages` · `gitpagedocs pages deploy` | Publishes the documentation that already exists. If the project has none, it first writes the starter site. |
| `gitpagedocs document --push` | Writes the documentation with AI and then publishes it. |
| `gitpagedocs ai` | Sets up and writes the documentation with AI. Before writing, offers to publish. |
| `gitpagedocs pages actions` | Only sets up GitHub Pages to be built by GitHub Actions. It neither writes nor pushes anything. |

Examples:

```bash
gitpagedocs deploy                                              # publishes what exists, asking for confirmation
gitpagedocs --push --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
npx @gitpagedocs/cli --push --owner your-user --repo your-repository --path docs
```

The `--owner`, `--repo`, `--path`, `--push` and `--output` options are accepted before or after the command. The command exits with code `0` when it did what was asked, `1` when it could not, and `130` when the person cancelled a question.

## Overview of the flow

```mermaid
flowchart TD
    A[Publish command] --> B{Repository known?<br/>--owner/--repo or origin}
    B -- no --> X1[Stops: asks for --owner and --repo]
    B -- yes --> C[Chooses the site path<br/>--path, publishPath or question]
    C --> D{Preliminary checks}
    D -- folder inside another repository<br/>detached HEAD<br/>different origin --> X2[Stops before writing anything]
    D -- ok --> E[Writes or keeps the documentation]
    E --> F{Folder has .git?}
    F -- no --> G[Asks: git init?]
    F -- yes --> H[Writes gitpagedocs-pages.yml]
    G --> H
    H --> I[git add + commit of the published paths only]
    I --> J[git push -u origin branch]
    J -- fails --> K[git pull --rebase --autostash<br/>and a new push]
    J -- ok --> L[gh api: Pages with build_type=workflow]
    K --> L
    L --> M[Shows the site address and the Actions link]
    M --> N[GitHub Actions builds and publishes]
```

## How the repository is chosen

Publishing needs to know the owner (`owner`) and the name (`repo`) of the repository on GitHub. The choice follows this order:

1. **Command line.** `--owner` and `--repo` take priority.
2. **Questions in the terminal.** If either is missing, the CLI asks first for the owner and then for the repository. In `deploy` and `pages actions`, the questions are `GitHub owner:` and `GitHub repository:`. The suggested answer comes from the clone's `origin`, and Enter accepts it. Since publishing does not work without a repository, an empty answer is refused with `A name is needed.` `ai` and `document --push` do not ask: they use the `origin`.
3. **No terminal.** This applies in CI, in pipes, with `--no-interactive`/`--yes`/`-y` or with `config.interactive: false`. In these cases, `--push`, `deploy` and `pages` fill in whatever is missing from the clone's `origin`. Plain `gitpagedocs` without `--push`, however, does not read the clone: the site is only linked to a repository if `--owner` and `--repo` are given.

The `origin` is only used when it points to GitHub. The accepted hosts are `github.com`, `www.github.com` and `ssh.github.com`, in the forms `https://github.com/owner/repo(.git)`, `ssh://git@github.com/owner/repo.git` and `git@github.com:owner/repo.git`.

Accepted names contain only letters, numbers, `.`, `_` and `-`. Any other value is refused:

```text
--owner "two words" is not a name GitHub accepts. Use letters, numbers, ".", "_" and "-".
```

If no repository is found, the command stops with this message:

```text
Publishing needs the GitHub owner and repository: pass "--owner <owner> --repo <repo>", or run it in a clone whose origin is on GitHub.
```

## The site path and the final address

The path is the address folder under which the documentation is served. It comes, in this order:

1. from `--path`;
2. in a terminal, from a question, whose suggested answer is the configured value:
   - in `gitpagedocs`, the question is `GitHub Publish Path (optional):`;
   - in `deploy`, the question is `Folder of the site to publish under ("/" is its root):`;
3. without a terminal, from the `publishPath` key of `.gitpagedocsconfig`.

Path rules:

- Leading and trailing slashes are dropped, and `\` becomes `/`. So ` /docs/ ` and `\docs` both result in `docs`.
- Empty or `/` means the root of the site.
- The path is **a single folder**, made of letters, numbers, `.`, `_` and `-`. `.` and `..` are not accepted. `docs/api` and `my docs` are refused with:

```text
Use one folder name of letters, numbers, ".", "_" and "-", such as "docs"; leave it empty for the root of the site.
```

The site address is computed from the owner (always lowercase), the repository and the path:

| Repository | Path | Address |
| --- | --- | --- |
| `Vidigal-code/git-page-docs-example` | empty | `https://vidigal-code.github.io/git-page-docs-example/` |
| `Vidigal-code/git-page-docs-example` | `docs` | `https://vidigal-code.github.io/git-page-docs-example/docs/` |
| `Ada/ada.github.io` (repository named after the owner) | empty | `https://ada.github.io/` |
| `ada/Ada.GitHub.io` | `docs` | `https://ada.github.io/docs/` |
| `Ada/someone.github.io` (another owner's `.github.io`) | empty | `https://ada.github.io/someone.github.io/` |

In a terminal, the address is shown as `Site address` before the question about publishing. `deploy` asks for confirmation with `Publish <folder>/ to <address>?`. Each version of the documentation also has its own address, `/v/<version>/`. For example:

```text
https://your-user.github.io/your-repository/docs/v/0.0.22/?lang=en
```

## Checks before writing

Publishing is checked **before** any file is written. The check is repeated right before the push, because the clone may have changed while the documentation was being written. The command stops, explaining what to do, in these cases:

- **The folder is inside another git repository.** GitHub only runs the workflow at the root of the repository. The solution is to publish from the root and use `--output <folder>` to keep the documentation in a subfolder.
- **The clone is on no branch (detached HEAD).** The solution is to switch to the branch the site is published from with `git switch <branch>`.
- **The `origin` does not point to GitHub.** The CLI suggests pointing it to the given repository:
  ```bash
  git remote set-url origin https://github.com/<owner>/<repo>.git
  ```
- **The `origin` is another GitHub repository.** The solution is to publish with the `origin`'s `--owner`/`--repo` or to point `origin` to the given repository. The comparison ignores case, as GitHub itself does.

Other behaviors:

- A clone **without** an `origin` gets `https://github.com/<owner>/<repo>.git` as its `origin` at push time.
- `deploy` also stops when the documentation folder is in the format of an earlier version or has missing files. In that case, the site must be written again with `gitpagedocs` before publishing.
- If the folder is not a git repository, the CLI asks in the terminal `This folder is not a git repository. Create one here (git init)?`, with "yes" as the default answer. Without a terminal, or with the answer "no", the command stops with: `run "git init" here, then publish again.`

## The `gitpagedocs-pages.yml` workflow

The CLI writes `.github/workflows/gitpagedocs-pages.yml` with the name `Deploy GitPageDocs`. The workflow:

- runs on every push to the **clone's current branch**, and can also be triggered manually (`workflow_dispatch`);
- clones the viewer's code (`Vidigal-code/git-page-docs`) into `.gitpagedocs-runtime`;
- copies the project's documentation folder and layouts folder into that clone;
- builds the static site with Next.js and publishes it to Pages.

The steps of the `build` job, which runs on `ubuntu-latest`, are:

| Step | Action |
| --- | --- |
| `Checkout target repository` | `actions/checkout@v4` |
| `Setup Node` | `actions/setup-node@v4` with `node-version: "24"` |
| `Setup Pages` | `actions/configure-pages@v5` with `enablement: true` |
| `Prepare runtime source` | `git clone --depth 1` of the viewer. Copies the layouts folder and the documentation folder over the clone's `gitpagelayouts` and `gitpagedocs` and chooses the icon. |
| `Setup pnpm` | `pnpm/action-setup@v4`, reading `.gitpagedocs-runtime/package.json` |
| `Install runtime dependencies` | `pnpm install --frozen-lockfile` |
| `Build static site with target repository path` | `pnpm exec next build frontend && mv frontend/out out` |
| `Add .nojekyll` | creates `out/.nojekyll` |
| `Upload artifact` | `actions/upload-pages-artifact@v3` with `./.gitpagedocs-runtime/out` |

Then the `deploy` job uses `actions/deploy-pages@v4`, with `timeout: 900000`, `error_count: 30` and `reporting_interval: 10000`. It runs in the `github-pages` environment.

Global workflow settings:

- **Permissions:** `contents: read`, `pages: write` and `id-token: write`.
- **Concurrency:** group `pages`, without cancelling runs in progress.
- **Job variables:** `GITHUB_ACTIONS: "true"` and `GITHUB_REPOSITORY`. The `GITPAGEDOCS_REPOSITORY_SEARCH` variable is only true in the `Vidigal-code/git-page-docs` repository itself. In any other project, the site's home page is that project's documentation, not the repository search.

### With a path (`--path`)

When there is a path, the build receives `GITPAGEDOCS_PATH`. Afterwards, two steps move the output into the subfolder and redirect the root. Excerpt generated for `--path docs`:

```yaml
      - name: Build static site with target repository path
        run: pnpm exec next build frontend && mv frontend/out out
        working-directory: .gitpagedocs-runtime
        env:
          GITPAGEDOCS_PATH: "docs"

      - name: Relocate output to custom docs path
        run: |
          mkdir -p .gitpagedocs-runtime/out_new/docs
          mv .gitpagedocs-runtime/out/* .gitpagedocs-runtime/out_new/docs/
          rm -rf .gitpagedocs-runtime/out
          mv .gitpagedocs-runtime/out_new .gitpagedocs-runtime/out
          # GitHub Pages only looks for the page of an unknown address at the root of the site.
          cp .gitpagedocs-runtime/out/docs/404.html .gitpagedocs-runtime/out/404.html

      - name: Redirect site root to custom docs path
        run: printf '%s' '<!doctype html><meta http-equiv="refresh" content="0; url=./docs/"><title>Redirecting</title><a href="./docs/">Documentation</a>' > .gitpagedocs-runtime/out/index.html
```

The result is this:

- the site root redirects to `./docs/`;
- an unknown address shows the site's 404 page.

During the build, the Next.js base path is `/<repo>` followed by `/<path>`. In the `<owner>.github.io` repository, the base path is just `/<path>`, because Pages serves that repository at the root of the domain.

### Folders with other names and the icon

- If the documentation is in a folder other than `gitpagedocs` and that folder does not exist in the push, the workflow fails with this message:
  ```text
  ::error::The documentation folder <folder> was not found. Generate the documentation again if it was renamed.
  ```
- If the layouts folder has a name other than `gitpagelayouts` and does not exist, the workflow only warns (`::warning::`) and uses the official layouts.
- The site icon is looked up in this order:
  1. `icon.svg` at the project root;
  2. `<documentation folder>/icon.svg`;
  3. the viewer's default icon.

### When a workflow with that name already exists

The file is always rewritten. If the previous content was different, the CLI warns and explains how to recover it:

```text
  Replaced .github/workflows/gitpagedocs-pages.yml: "git log -p -- .github/workflows/gitpagedocs-pages.yml" shows what it said before.
```

Differences only in line endings (`\r\n` versus `\n`) do not count as a replacement.

## Commit and push

The commit includes **only** these paths:

- the documentation folder (by default `gitpagedocs`, or the one from `--output`);
- `.github/workflows/gitpagedocs-pages.yml`;
- `gitpagedocsconfig.json` and the other forms of that file, when they exist;
- the layouts folder (`gitpagelayouts`), when it exists.

Nothing else the person has changed or staged with `git add` goes into the commit. The sequence executed is this:

```bash
git branch --show-current
git remote get-url origin            # if it fails: git remote add origin https://github.com/<owner>/<repo>.git
git -c core.safecrlf=false add -- gitpagedocs .github/workflows/gitpagedocs-pages.yml gitpagedocsconfig.json gitpagelayouts
git diff --cached --quiet -- <the same paths>
git -c core.safecrlf=false commit --quiet -m "docs: publish the documentation site" -- <the same paths>
git push -u origin main
```

Details of the sequence:

- `core.safecrlf=false` avoids a line-ending conversion warning for each of the thousands of published files.
- If nothing changed, there is no commit, but the branch is pushed anyway. The message in that case is `Nothing new to commit: <branch> was pushed as it is.`
- If the push is rejected, which usually means the remote has commits the clone does not have, the CLI runs `git pull --rebase --autostash origin <branch>` and tries the push a second time. `--autostash` stashes and restores uncommitted changes to other files.
- Programs receive their arguments as a list, never as a shell line. `git` and `gh` are located on the `PATH` before running.

## Setting up GitHub Pages

After the push, the CLI uses the GitHub CLI (`gh`) so that Pages is built by GitHub Actions. The request format changes depending on whether the repository already has Pages enabled, so the CLI tries each form until one is accepted:

```bash
gh api -X PUT  repos/<owner>/<repo>/pages -f build_type=workflow
gh api -X POST repos/<owner>/<repo>/pages -f build_type=workflow
gh api -X POST repos/<owner>/<repo>/pages -f "source[branch]=<branch>" -f "source[path]=/"
gh api -X PUT  repos/<owner>/<repo>/pages -f "source[branch]=<branch>" -f "source[path]=/" -f build_type=workflow
```

For this, `gh` must be installed and authenticated. If it is missing, publishing does **not** stop: the CLI shows a warning with what to do manually.

To redo only this step, use:

```bash
gitpagedocs pages actions
```

This command asks `Set GitHub Pages of <owner>/<repo> to be built by GitHub Actions?` and uses the current branch. If it succeeds, it shows `GitHub Pages is set to be built by GitHub Actions.` If not, it exits with an error and the corresponding guidance.

## What the command shows

Example output of a publish:

```text
  Publishing gitpagedocs/ to vidigal-code/energy-bill-ai-parser.
  Committed and pushed to main.
  Site: https://vidigal-code.github.io/energy-bill-ai-parser/git-docs/
  GitHub builds it in a few minutes: https://github.com/vidigal-code/energy-bill-ai-parser/actions
```

With `config.logging` enabled, the day's log records `site published` with the repository, the branch, the address and whether there was a commit.

## When publishing fails

Before publishing, `gitpagedocs doctor` checks the prerequisites:

- `git` is required, and its absence fails the check;
- `gh` is optional and only needed to set up Pages.

| Symptom | Cause | What to do |
| --- | --- | --- |
| `Publishing needs the GitHub owner and repository...` | The repository was not given and the `origin` is not on GitHub. | Pass `--owner` and `--repo`, or run in a clone whose `origin` is on GitHub. |
| `This folder is inside the git repository ...` | The command was run in a subfolder of a repository. | Run at the repository root and use `--output <folder>`. |
| `This clone is on no branch (detached HEAD)...` | Detached HEAD. | `git switch <branch>` and publish again. |
| `The origin of this clone is ...` | The `origin` points elsewhere. | Use the `origin`'s `--owner`/`--repo` or `git remote set-url origin https://github.com/<owner>/<repo>.git`. |
| `This folder is not a git repository...` | There is no `.git` and nobody authorized `git init`. | `git init` and publish again. |
| `The documentation was committed, but "<branch>" could not be pushed...` | The push also failed after the `pull --rebase`. | Read what git printed, fix it (conflict, credentials, permission) and run `git push -u origin <branch>`. The commit is already made. |
| `GitHub Pages was not set up, because the GitHub CLI (gh) is not installed...` | `gh` is not installed. | Open `https://github.com/<owner>/<repo>/settings/pages` and choose **GitHub Actions** as the source. Then run the workflow again at `https://github.com/<owner>/<repo>/actions`. |
| `GitHub refused to set up GitHub Pages for this account...` | The account does not have permission for the Pages API. | The same manual fix as in the previous row. |
| First workflow run fails | Pages was not yet set up for Actions when the push triggered the workflow. | After setting up Pages, run the workflow again from the Actions tab (`workflow_dispatch`). |
| `::error::The documentation folder ... was not found` in Actions | The documentation folder was renamed or was not pushed. | Generate the documentation again and publish. |
| `deploy` says the site cannot show what the folder contains | The documentation is in an old format or has missing files. | Run `gitpagedocs` to rewrite the site and then publish. |

## Standalone distribution with `--home`

`gitpagedocs --home` builds **the site itself**, already with its home page, as static files that any server can serve. Along with the site, it generates a `Dockerfile` and a `README.md`.

The published CLI package does not include the Next.js viewer. Therefore, the command only runs in a checkout of `https://github.com/Vidigal-code/git-page-docs` with dependencies installed. Outside of it, it stops with:

```text
--home builds the site from its source: run it in a checkout of https://github.com/Vidigal-code/git-page-docs (there is no frontend/ here).
```

```bash
npx @gitpagedocs/cli --home
cd gitpagedocshome
npx serve .
```

In the checkout, the `pnpm run gitpagedocs:home` script runs the same command (`node cli/index.mjs --home`).

### Options

| Option | Effect |
| --- | --- |
| `--output <folder>` | Output folder inside the project. The default is `gitpagedocshome`. The project folder (`.`) is not accepted. |
| `--path <path>` | Path under which the site will be served. Accepts one or more folders made of letters, numbers, `.`, `_` and `-`. |
| `--search true\|false` | `true` makes the home page the repository search. `false`, the default, makes it the documentation. |

### What happens

1. **The output folder is emptied.** If it contains files that are not from a previous generation, recognized by the `README.md` that starts with `# GitPageDocs Home`, the rule is this:
   - in a terminal, the CLI asks whether to replace everything, unless `config.overwrite` is `true`;
   - without a terminal, the command stops, unless `config.overwrite` is `true` (`gitpagedocs config set config.overwrite true`).
2. **The starter site is written** to `gitpagedocs/`, with the official layouts. Documentation that already exists stays in place.
3. **The viewer is built** with `npx next build frontend`, with these environment variables:
   - `GITHUB_ACTIONS=true`;
   - `GITPAGEDOCS_REPOSITORY_SEARCH`, according to `--search`;
   - `GITPAGEDOCS_BASE_PATH=/<path>`;
   - `GITPAGEDOCS_PATH=<path>`.

   This step takes a few minutes. If `frontend/out/` does not exist at the end, the command stops.
4. **The output folder is filled** with:
   - the contents of `frontend/out/`;
   - a copy of `gitpagedocs/`;
   - `.env`, `Dockerfile`, `README.md` and `.nojekyll`.

The `.env` records how the site was built:

```bash
# Git Page Docs: how this site was built.
# "true" turns the home that searches repositories on.
GITPAGEDOCS_REPOSITORY_SEARCH=false

# Path the site is served under, as in localhost:3000/git-page-docs.
# GITPAGEDOCS_PATH=git-page-docs
```

The `Dockerfile` serves the files with nginx:

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

At the end, the CLI shows how to serve the site:

```bash
cd gitpagedocshome && npx serve .
cd gitpagedocshome && docker build -t gitpagedocshome . && docker run -p 8080:80 gitpagedocshome
```
