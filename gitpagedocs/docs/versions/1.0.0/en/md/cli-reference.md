# Command line: commands, options and prompts

The `@gitpagedocs/cli` package installs the `gitpagedocs` command. This command does four things:

- writes a project's documentation site;
- documents the project with AI;
- publishes the site with GitHub Pages;
- starts the MCP server.

This page describes, for each command, what it does, which options it accepts, what it asks in the terminal and what it does when no one can answer.

```bash
npm install -g @gitpagedocs/cli   # installs the `gitpagedocs` command
gitpagedocs                       # writes the site of the current project, asking for what is missing

# or without installing:
npx @gitpagedocs/cli
```

The CLI requires Node.js 22.12 or newer. The questions and messages appear in English, and this page reproduces them as the terminal shows them.

## Overview of the commands

| Command | What it does |
| --- | --- |
| `gitpagedocs` | Writes the site in the current folder. In the terminal, asks for the layouts, the repository, the AI provider and where to publish |
| `gitpagedocs --home [--search true\|false]` | Generates the site itself as static files in `gitpagedocshome/`. Only works in a checkout of the Git Page Docs repository |
| `gitpagedocs ai` | Configures the AI documentation question by question, writes the documentation and offers to publish it |
| `gitpagedocs document [scope] [path]` | Writes the AI documentation from the saved settings. The `scope` can be `repo`, `file` or `folder` |
| `gitpagedocs document:repo` · `document:file [path]` · `document:folder [path]` | Do the same, each with a fixed scope |
| `gitpagedocs chat [question...]` | Chats with a model (`--system`, `--project`) |
| `gitpagedocs deploy` · `pages` · `pages deploy` | Publish the existing documentation with GitHub Pages |
| `gitpagedocs pages actions` | Configures the repository's GitHub Pages to be built by GitHub Actions, and nothing else |
| `gitpagedocs config` | Opens a menu that changes each setting step by step |
| `gitpagedocs config show [--json]` · `path [folder]` · `keys` · `get <key>` · `set <key> <value>` · `languages` · `language <words...>` · `clear` | Read, move, change or remove the configuration and the site's languages |
| `gitpagedocs password` | Makes the site ask for a password before showing the documentation |
| `gitpagedocs setup` | Repeats the first-run questions |
| `gitpagedocs provider [id]` · `models [provider]` | List the AI providers and their models |
| `gitpagedocs info [topic] [--json]` | Explain what the CLI does and how this project is configured |
| `gitpagedocs doctor` | Checks what the CLI needs on the machine and in the project |
| `gitpagedocs docs` | Rewrites the managed regions of README, CONTRIBUTING and SECURITY |
| `gitpagedocs mcp` · `mcp start` | Start the project's MCP server over stdio |
| `gitpagedocs version` · `-v` · `--version` | Show the version |
| `gitpagedocs update` | Reports whether a newer version has been published and how to install it |
| `gitpagedocs help [command]` · `-h` · `--help` | Show the commands and options, for all commands or for one |

`gitpagedocs info commands` prints the same list with each command's arguments.

## Global options

Global options can come before or after the command. The two lines below are equivalent:

```bash
gitpagedocs --provider anthropic document
gitpagedocs document --provider anthropic
```

| Option | Effect |
| --- | --- |
| `--owner <owner>` | GitHub owner of the repository the site is published from |
| `--repo <repo>` | GitHub repository the site is published from |
| `--path <folder>` | Folder of the address under which the documentation is published, for example `docs` |
| `--push` | Commits and pushes the documentation and configures GitHub Pages |
| `--output <folder>` | Documentation folder inside the project (default: `gitpagedocs`) |
| `--layoutconfig` | Generates the layouts in the project instead of using the official ones |
| `--layouts-dir <folder>` | Folder of the local layouts (default: `gitpagelayouts`) |
| `--provider <name>` | AI provider for this run, by name or id |
| `--model <name>` | Model for this run |
| `--project-name <name>` | Configuration entry to use (default: the folder name) |
| `--home` | Generates the site itself as static files (in a checkout of the Git Page Docs repository) |
| `--search <true\|false>` | Only valid with `--home`. Defines whether the home page is the repository search (`true`) or the documentation (`false`) |
| `-i, --interactive` | Asks for what the command line does not provide, even if the configuration turns questions off |
| `--no-interactive` | Never asks. Uses the options, the configuration and the defaults |
| `-y, --yes` | Same as `--no-interactive` |
| `-v, --version` | Shows the version |
| `-h, --help` | Shows the commands and options |

Some rules apply to these values:

- **`--provider`** accepts the id (`anthropic`) or the name (`Anthropic (Claude)`). An unknown name stops the command with `--provider "<name>" is not a provider the CLI knows: run "gitpagedocs provider" to list them.`
- **`--owner` and `--repo`** only accept names that GitHub accepts: letters, numbers, `.`, `_` and `-`.
- **`--project-name`** must be a valid name. Without the option, the name comes from the current folder. If the folder has no usable name, the CLI asks for `--project-name <name>`.
- **`--search`** without `--home` ends with `--search belongs to --home.`

The site folders are chosen in this order of priority:

1. `--output` and `--layouts-dir`;
2. `outputDir` and `layoutsDir` from the project configuration;
3. the folders the project itself declares in `gitpagedocsconfig.json`;
4. the default folders `gitpagedocs/` and `gitpagelayouts/`.

### Options and commands that no longer exist

Earlier versions accepted some names that are now refused with an explicit message and exit code `1`:

| Typed | Refusal |
| --- | --- |
| `--build`, `--serve`, `--full`, `--ai`, `--pages-actions`, `--user` | `unknown option '<option>'` |
| `init`, `providers` | `Unknown command "<word>".` |

Any other stray word is also refused, for example `Unknown command "x". Run "gitpagedocs help" to see the commands and options.` A command that receives too many arguments also fails, such as `doctor everything` (`too many arguments for 'doctor'`). The same applies to a missing required argument, such as `config get` (`missing required argument 'key'`).

## When the CLI asks

Before asking any question, the CLI checks whether someone can answer it:

- **Terminal:** there is a terminal only when standard input and standard output are both a terminal (TTY), and neither of the variables `CI` or `GITHUB_ACTIONS` is `true`.
- **Decision order:** when there is a terminal, `--interactive` turns questions on. Otherwise, `--no-interactive` or `--yes` turn them off. Without any of these options, `config.interactive` from `.gitpagedocsconfig` applies.

```mermaid
flowchart TD
  A[Command started] --> B{stdin and stdout are TTY<br/>and CI/GITHUB_ACTIONS ≠ true?}
  B -- no --> N[Nothing is asked]
  B -- yes --> C{--interactive / -i?}
  C -- yes --> S[Asks for what is missing]
  C -- no --> D{--no-interactive or --yes / -y?}
  D -- yes --> N
  D -- no --> E{config.interactive}
  E -- true --> S
  E -- false --> N
```

The questions appear in the format of the prompts library: text, select, multiselect, confirm and masked field. In text questions, pressing Enter accepts the suggested value. Abandoning a question, for example with Ctrl+C, ends the command with `Cancelled.` and code `130`.

The commands that talk to the person are `gitpagedocs`, `ai`, `document` and `config`. When they can ask, they first show the banner:

```text
  Git Page Docs
  by Vidigal-code
  https://github.com/Vidigal-code/git-page-docs
```

If no configuration exists yet, these commands ask the first-run questions before continuing. The same questions are described under `gitpagedocs setup`, further below.

## `gitpagedocs`: writing the site

Without a command, `gitpagedocs` writes the site of the current folder. In the terminal, it asks the questions below, in this order:

| Question | Type | When it is asked / what it means |
| --- | --- | --- |
| `Layout source` | select | Not asked with `--layoutconfig`. Options: `Official layouts (remote)` (nothing is written to the repository), `Local layouts` (generated in `<layoutsFolder>/`) and, if the site already reads layouts from its own address, `The layouts the site has now`. Starts on what the site already uses, or on `Local layouts` if `--layouts-dir` is given |
| `Layouts folder (inside the project):` | text | Only if `Local layouts` was chosen without `--layouts-dir` |
| `GitHub owner (optional):` | text | Not asked with `--owner`. Suggests the owner of the clone's `origin` |
| `GitHub repo (optional):` | text | Not asked with `--repo`. Suggests the repository of `origin` |
| `GitHub IA (optional):` | select | `No AI` (the starter site; the existing documentation is kept) or one of the providers. Starts on `--provider`, on the saved provider or on `No AI` |
| `GitHub IA API-KEY (optional):` | masked | Key of the chosen provider. If left empty for a provider that requires a key, the CLI writes the starter site |
| `GitHub Publish Path (optional):` | text | Only if the repository is known and there is no `--path`. Suggests the path from the last run. `/` means the root |
| note `Site address` | — | Shows the address the site will have |
| `GitHub Publish (optional):` | confirm | Not asked with `--push`. Default: no |

With `--push`, the owner and the repository are required. In that case, an empty answer is refused with `A name is needed.`

The chosen provider and the publish path are saved in the project entry. The next run suggests them first.

After the questions, the CLI writes the site:

- **With provider and key:** the model writes the project's documentation.
- **Without provider or without key:** the CLI writes the starter site (`config.json`, `langs/`, `docs/`, `icon.svg`).
- **With publishing chosen:** the site is published right after.

What happens to an existing site is covered in "The gitpagedocs/ folder: config.json, languages, versions and pages".

```bash
gitpagedocs --layoutconfig
gitpagedocs --output docs --layouts-dir layouts
gitpagedocs --push --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
```

### `--home` and `--search`

`gitpagedocs --home` generates the viewer itself as a static site. The command only works where `frontend/package.json` exists, that is, in a checkout of `https://github.com/Vidigal-code/git-page-docs`.

Rules for the options that accompany `--home`:

- **`--output`** chooses the destination folder. The default is `gitpagedocshome`, and `--output .` is refused.
- **`--path`** defines the base path, made of folder names with letters, numbers, `.`, `_` and `-`.
- **`--search true`** makes the home page the repository search.

If the destination folder contains files that do not come from an earlier home, the CLI asks `<folder>/ already holds files that are not an earlier home. Replace everything in it?`, with default no. The question is not asked when `config.overwrite` is on. Without a terminal, the command stops and suggests another folder or `gitpagedocs config set config.overwrite true`.

The generated distribution is detailed in "Publishing with GitHub Pages".

```bash
gitpagedocs --home --search true
```

## AI documentation

### `gitpagedocs ai`

`gitpagedocs ai` configures the AI documentation and then writes it. The answers are saved as project settings. The questions are:

| Question | What it stores |
| --- | --- |
| `AI provider:` | `provider` |
| `Model:` | `model`, saved only if it differs from the model the project would inherit |
| `Languages (the first is the main one):` | `languages` (`pt`, `en`, `es`) |
| `What to document (folders, files or GitHub addresses, separated by commas):` | `paths`. At least one item is required |
| `Folder of the site (inside the project):` | `outputDir` |
| `What the AI should know about the documentation you want:` | `contextPrompt` |

Then, if the repository is known from the options or from `origin`, the command offers to publish with `GitHub Publish Path (optional):` and `GitHub Publish (optional):`. Finally, it asks for the provider's key in a masked field.

Without a terminal, `ai` asks nothing. It writes with the settings as they are and only publishes with `--push`.

### `gitpagedocs document`

`gitpagedocs document` writes the documentation with the saved settings and does not offer to publish. To publish, use `--push`. A scope replaces the saved `paths` for this run only:

| Form | What is read |
| --- | --- |
| `document` | The `paths` from the settings |
| `document repo` · `document:repo` | The whole project (`.`) |
| `document file <path>` · `document:file <path>` | A file |
| `document folder <path>` · `document:folder <path>` | A folder |

Without the path, the terminal asks `File to document:` or `Folder to document:`. Without a terminal, the command stops with `Name the file to document: gitpagedocs document:file <path>.`

An unknown scope is refused with `Unknown scope "<x>": use repo, file, folder.`

```bash
gitpagedocs document                 # writes with the saved settings
gitpagedocs document folder src/api  # documents a folder instead of the saved paths
gitpagedocs document --push          # writes and then publishes
```

### Provider, model and key

The provider for a run is the one from `--provider` or, failing that, the one saved for the project. If neither exists:

- **With a terminal:** the CLI asks `AI provider:` and saves the answer.
- **Without a terminal:** the command stops with `No AI provider is set for <project>: run "gitpagedocs ai" in a terminal, or "gitpagedocs config set project.provider <name>".`

The model is the one from `--model` or the one saved for that same provider. A model or endpoint saved for another provider is not used.

The provider's key is asked at each run, in a masked field. Without a terminal, it is read from the provider's environment variable, and `gitpagedocs provider <id>` shows the name of that variable. If the variable does not exist, the command stops.

When the provider stops responding before the documentation is complete:

- **With a terminal:** the CLI lists what is missing and asks `Write the documentation without it?`, with default no.
- **Without a terminal:** nothing is written and the command ends with an error, listing what is missing.

The details are in "Documenting a project with AI".

### `gitpagedocs chat`

`gitpagedocs chat` chats with a model. With a question, or with text sent through a pipe, the command prints the answer and exits. Without a question, in the terminal, it opens a conversation.

| Option | Effect |
| --- | --- |
| `--system <instructions>` | What the model receives before the conversation, in place of the usual instructions |
| `--project` | Answers from the text files of the current folder. The most relevant excerpts go along with each question, and the sources are printed (`Sources: ...`) |

```bash
gitpagedocs chat                                  # conversation: /clear · /help · /exit (or Ctrl+C twice)
gitpagedocs chat "what does this project do?"     # one answer, then the command exits
git diff | gitpagedocs chat "review this diff"    # the piped text is attached to the question
gitpagedocs chat --provider gemini --model gemini-2.5-pro --system "Answer in Portuguese" "..."
gitpagedocs chat --project "where is the API key read?"
```

Inside a conversation, each line typed is a message:

| Input | Effect |
| --- | --- |
| `/clear` | Forgets the conversation |
| `/help` | Shows the help |
| `/exit` · `/quit` | Exits |
| Ctrl+C during an answer | Interrupts the answer without leaving the conversation |
| Ctrl+C twice | Exits (`Press Ctrl+C again to exit.`) |

The answer goes to standard output. The `› ` prompt, the notices and the final line with the provider and the time (`<label> · 1.2s`) go to standard error. This way, the answer can be redirected without noise.

An answer that fails during the conversation does not end the conversation. Without a terminal and without a question, the command stops with `Give the question: gitpagedocs chat "your question", or pipe it in.`

## Publishing

### `gitpagedocs deploy`, `pages` and `pages deploy`

The three commands are equivalent: they publish the existing documentation. `pages` alone runs `pages deploy`.

The command follows these steps:

1. If the documentation folder is in a format the site cannot display, the command stops and asks for the site to be written again with `gitpagedocs`.
2. Asks `GitHub owner:` and `GitHub repository:`, with `origin` as the suggestion. Both are required. Without a terminal, the names come from `--owner`/`--repo` or from the clone's `origin`.
3. Without `--path`, asks `Folder of the site to publish under ("/" is its root):`, suggesting the saved `publishPath`.
4. Confirms `Publish <folder>/ to <address>?`, with default yes.
5. If there is no site yet, writes the starter site first.
6. If the folder is not a git repository, asks `This folder is not a git repository. Create one here (git init)?`. Without a terminal, it stops and asks for `git init`.

```bash
gitpagedocs deploy
gitpagedocs pages deploy --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
```

Before writing anything, publishing checks three conditions and stops, explaining what to do, if any of them fails:

- the folder cannot be inside another git repository;
- the clone must be on a branch;
- `origin` must be the indicated repository.

These checks, the `gitpagedocs-pages.yml` workflow and the final address are covered in "Publishing with GitHub Pages".

### `gitpagedocs pages actions`

`gitpagedocs pages actions` only configures the repository's GitHub Pages to be built by GitHub Actions, through the GitHub CLI (`gh`). The repository is obtained as in `deploy`, and the command confirms with `Set GitHub Pages of <owner>/<repo> to be built by GitHub Actions?`.

If `gh` is not installed, or if GitHub refuses the change, the command ends with an error and indicates where to choose "GitHub Actions" in the repository's Pages settings.

## Configuration, password and first run

### `gitpagedocs config`

In the terminal, `gitpagedocs config` opens the `What do you want to configure?` menu:

| Menu option | Section |
| --- | --- |
| `Defaults of every project` | `global` |
| `This project (<project>)` | the project's entry in `projects` |
| `How the CLI behaves` | `config` |
| `Where the configuration is saved` | asks `Folder where .gitpagedocsconfig is saved:` |
| `Show the configuration` | same as `config show` |
| `Done` | exits |

Inside a section, each key appears with its current value and is edited by the most suitable type of question:

- **Switches:** confirm.
- **Fixed choices:** select.
- **`provider`:** select among the providers or `(not set)`.
- **`languages`:** multiselect.
- **Other keys:** text. In `global` and in the project, `-` or an empty answer removes the key.

Without a terminal, `config` prints the same as `config show`.

### `config` subcommands

| Subcommand | Effect |
| --- | --- |
| `config show [--json]` | Shows the file (`global`, the project, `config`) and what a run in this folder uses: provider, model, languages, paths, site folder, publish path. With `--json`, prints `{ "file", "exists", "config" }` |
| `config path [folder]` | Shows where `.gitpagedocsconfig` is. With a folder, starts storing it there |
| `config keys` | Lists each key with what it stores |
| `config get <key>` | Shows a key. A missing value appears as `(not set)` |
| `config set <key> <value>` | Changes a key. An empty value (`""`) removes a key from `global` or from the project |
| `config languages` | Lists the languages registered in `site.languages` of the site's `config.json` |
| `config language [name] <on\|off\|path\|add\|remove> [file]` | Changes a site language |
| `config clear` | Removes the configuration file. In the terminal, confirms with `Remove <path>?` (default no) |

```bash
gitpagedocs config show
gitpagedocs config path ~/Documents/gitpagedocs
gitpagedocs config set global.provider "Anthropic (Claude)"
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
gitpagedocs config set config.overwrite true
gitpagedocs config get project.languages
gitpagedocs config clear
```

The keys and their values are covered in "The .gitpagedocsconfig file, key by key".

In `config language`, the name and the action can come in any order (`pt off` or `off pt`). Without the name, the terminal asks:

- for `add`: `Name of the language to add (for example de, pt-BR, Deutsch):`;
- for the other actions, a select: `Language to turn on:`, `Language to turn off:`, `Language to point to another file:` or `Language to remove:`.

Without a terminal, the name is required. The `path` action requires the file. The `add` action creates the new language's file from the default language's file.

Both language commands need a site that has already been written. If it does not exist, they stop with `<folder>/config.json was not found: run "gitpagedocs" to write the site, then manage its languages.`

```bash
gitpagedocs config languages
gitpagedocs config language pt off
gitpagedocs config language add de
gitpagedocs config language es path gitpagedocs/langs/es.json
```

### `gitpagedocs password`

`gitpagedocs password` makes the site ask for a password before showing the documentation. The command requires a terminal and a site that has already been written.

1. Asks `Documentation password:`, with at least 4 characters.
2. Asks `Confirm the password:`. If the two passwords differ, nothing is changed.
3. Writes `site.docsAccess` with `enabled: true` and the public key.
4. Prints the private key a single time; it also opens the documentation.

How it works on the site is covered in "The site viewer: search, navigation, languages and password".

### `gitpagedocs setup`

`gitpagedocs setup` repeats the first-run questions and requires a terminal. Without a terminal, it recommends `gitpagedocs config set <key> <value>`. The questions are:

1. Note `First run`: the answers can be changed later with `gitpagedocs config`, and a provider's key is never saved.
2. `Folder where .gitpagedocsconfig is saved:`
3. `Set the defaults of the AI documentation:`, with the options `Now` and `Later`.
4. With `Now`:
   - `AI provider that writes the documentation:` (`None for now` or a provider);
   - `Languages to document (the first is the main one):`;
   - `What the AI should know about the documentation you want:`.

The command accepts the hidden option `--first-run`, which only asks when there is no configuration yet. An `npm install -g` cannot ask these questions, because npm hides the output of install scripts. To answer them right at installation, use `--foreground-scripts`, or simply run `gitpagedocs`.

## Lookup and maintenance

| Command | Output |
| --- | --- |
| `provider` | Lists the providers with id, name and default model |
| `provider <id>` | Shows default model, capabilities, endpoint, how the key is obtained (`asked at each run, or read from <VAR>; never saved`, or `not needed`) and models |
| `models [provider]` | Lists the models of one provider or of all, marking the default with `(default)`. Any other name the provider accepts can also be configured |
| `info [topic] [--json]` | Topics: `project`, `structure`, `content`, `languages`, `commands`, `settings`, `ai`. An unknown topic ends with an error and lists the valid ones |
| `doctor` | Checks `node`, `git`, `gh (optional)`, `configuration`, `project folders`, `site` and, when present, `earlier settings` |
| `docs` | Rewrites the managed regions of `README.md`, `CONTRIBUTING.md` and `SECURITY.md`. Text outside the markers is left intact, and a missing file is created |
| `mcp` · `mcp start` | Writes `[gitpagedocs] Starting the MCP server over stdio (Ctrl+C stops it).` to standard error and reserves standard output for the protocol |
| `version` | Prints `gitpagedocs <version> (node <Node version>)` |
| `update` | Shows `Installed` and `Latest`, and the commands `npm i -g @gitpagedocs/cli@<version>` or `npm i -D @gitpagedocs/cli@<version>` |

`doctor` marks each check with one of these symbols:

| Mark | Meaning |
| --- | --- |
| `[ok]` | It is correct |
| `[x]` | Needs to be fixed |
| `[--]` | Missing, but not needed yet |
| `[!]` | Warning |

A missing `git` counts as a failure. A missing `gh` does not. If any check fails, the command ends with `<n> checks need attention.` and code `1`.

`update` queries the registry from `npm_config_registry`, or `https://registry.npmjs.org`, with a 6-second limit. If there is no response, `Latest` appears as `unknown`.

### New version notice

When a command finishes successfully in a terminal and `config.autoUpdate` is on, the CLI queries the registry, at most once every 24 hours and with a 2-second limit. The date of the last query is kept in `update-check.json`, in the CLI's folder. If there is a newer version, standard error shows:

```text
  gitpagedocs <new> was published (this is <current>): run "gitpagedocs update" to see how to install it.
```

The `update` command does not trigger this notice.

## Without a terminal

In CI, in a pipe, with `--no-interactive` or `--yes`, or with `config.interactive: false`, nothing is asked:

- **`gitpagedocs`** writes the starter site, with the official layouts or those the site already has. The clone's `origin` is not read. To write the site for a repository, provide `--owner` and `--repo`.
- **`gitpagedocs --push`, `deploy`, `pages` and `pages actions`** obtain the repository from `--owner`/`--repo` or from the clone's `origin`. The path comes from `--path` or from the saved `publishPath`.
- **AI commands** read the key from the provider's environment variable and stop if it does not exist. Without a configured provider, they also stop.
- **`ai`** uses the settings as they are. **`document:file` and `document:folder`** require the path.
- **Replacing existing documentation** stops the command, explaining why, unless `config.overwrite` is `true`.
- **A generation the provider does not let finish** writes nothing and lists what is missing.
- **`config`** prints the configuration. **`config clear`** removes the file without confirming. **`config language`** requires the name.
- **`password` and `setup`** refuse to run, because they need a terminal.
- **`chat`** requires a question, on the command line or through a pipe.

The progress indicator also adapts: without a terminal, each step becomes a `<step>...` line on standard error.

## Output and exit codes

Results go to standard output. Notices, progress and errors go to standard error.

An error the person can fix appears on a single line starting with `Error:`. This includes command-line errors, configuration errors, lack of connection and a file the system refuses to write. Refusals from the option parser are followed by `(Run "gitpagedocs help" to see the commands and options.)`. An unexpected error is shown with the stack, so that it can be reported.

No message contains an API key: the value of any key from the run is removed from the text. At the end of each command, successful or not, the run's keys are erased from memory. A failure is recorded in the day's log, except in two cases: when the person cancelled and when the parser refused the command line.

| Code | When |
| --- | --- |
| `0` | The command did what was asked. Includes `--help` and `--version` |
| `1` | The command could not: option or command refused, usage error, `doctor` check failure, unexpected error |
| `130` | The person cancelled a question or a confirmation (`Cancelled.`) |

```bash
gitpagedocs --no-interactive --owner vidigal-code --repo energy-bill-ai-parser
echo $?   # 0 when the site was written
```
