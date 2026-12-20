# The .gitpagedocsconfig file, key by key

The `.gitpagedocsconfig` file stores the settings of the `gitpagedocs` CLI. It holds three kinds of information:

- what to document and how, applying to every project;
- what changes in each project;
- how the CLI itself behaves (prompts, backups, logs, limits on AI requests).

All of them live in a single JSON file, one per user. The file is not inside the project.

The API key of an AI provider is **never** written to this file. It is asked for on each run or read from an environment variable, as explained on the page "Documenting a project with AI".

## Where the file is located

The file starts out in the CLI folder, inside the user's home folder. The path is the same on every platform:

| System | Default path |
| --- | --- |
| Windows | `C:\Users\<you>\.gitpagedocs\.gitpagedocsconfig` |
| macOS | `/Users/<you>/.gitpagedocs/.gitpagedocsconfig` |
| Linux | `/home/<you>/.gitpagedocs/.gitpagedocsconfig` |

Three mechanisms change this location:

- **`gitpagedocs config path <folder>`** stores the file in another folder from now on. The CLI folder then keeps a `location.json`, which records where the file is, for example `{ "configFile": "/home/ada/Documents/gitpagedocs/.gitpagedocsconfig" }`. When the file returns to the default location, this `location.json` is deleted.
- **`GITPAGEDOCS_CONFIG_DIR`** is an environment variable that points to a different CLI folder. The change applies only to the run in which the variable is set.
- **The first run** (or `gitpagedocs setup`) asks `Folder where .gitpagedocsconfig is saved:`, with the folder it is kept in already filled in as the answer.

The file keeps the name `.gitpagedocsconfig` in any folder. The folder can be written in three ways:

- `~` is the home folder. For example, `~/Documents/gitpagedocs` works even inside an answer in the terminal, where no shell expands `~`.
- A relative path starts from the folder where the command runs.
- A path that already ends in `.gitpagedocsconfig` points directly to the file.

When moving the file:

- if the destination does not have a `.gitpagedocsconfig` yet, the current file is copied there and deleted from the source;
- if the destination already has one, that one becomes the file in use, and the previous one stays where it was.

If `location.json` is damaged, commands stop with the message:

```text
<CLI folder>/location.json does not say where the configuration is. Delete it to use the default place, then run "gitpagedocs config path <folder>" to choose another.
```

```mermaid
flowchart TD
    A[gitpagedocs command] --> B{GITPAGEDOCS_CONFIG_DIR set?}
    B -- yes --> C[CLI folder = value of the variable]
    B -- no --> D["CLI folder = &lt;home&gt;/.gitpagedocs"]
    C --> E{Is there a location.json in the CLI folder?}
    D --> E
    E -- no --> F[Uses CLI folder/.gitpagedocsconfig]
    E -- yes, valid --> G[Uses the configFile path]
    E -- yes, damaged --> H[Error: delete location.json]
    F --> I{Does the file exist?}
    G --> I
    I -- no --> J[Default values in memory]
    I -- yes --> K[Reads and validates global, projects and config]
```

### Files from earlier versions

Versions 0.0.38 to 0.0.58 kept a `.gitpagedocsconfig` at the root of each project or in the system configuration folder. These files are no longer read.

To migrate:

1. Run `gitpagedocs doctor` to find a project's old file. The command also shows the documentation folder the file defined, when it differs from the one in use.
2. Set the same values with `gitpagedocs config`.
3. Delete the old file.

## Structure: global, projects and config

The file is an object with exactly three sections:

- **`global`** holds the documentation values every project starts from.
- **`projects`** is a list. Each entry holds what one project changes and is identified by `project`, the name of the folder where the command runs. The `--project-name` option points to a different entry.
- **`config`** defines how the CLI behaves, for all projects.

Example of a complete file:

```json
{
  "global": { "provider": "Anthropic (Claude)", "languages": ["pt", "en", "es"], "contextPrompt": "Write clear technical documentation for this project." },
  "projects": [
    { "project": "git-page-docs-example", "provider": "Anthropic (Claude)", "languages": ["pt", "en"], "paths": ["src"], "outputDir": "gitpagedocs/config.json" },
    { "project": "my-api-project", "provider": "OpenAI", "paths": ["src", "tests"], "languages": ["pt", "en"], "outputDir": "docs/api/config.json" },
    { "project": "git-page-docs", "paths": ["https://github.com/Vidigal-code/git-page-docs/tree/main/cli", "https://github.com/Vidigal-code/git-page-docs/tree/main/tools"], "languages": ["pt", "en"], "outputDir": "gitpagedocs/config.json" }
  ],
  "config": {
    "interactive": true, "autoUpdate": true, "versionControl": true, "backup": true, "overwrite": false,
    "logging": { "enabled": true, "level": "info", "outputDir": "logs" },
    "documentation": { "format": "markdown", "includeExamples": true, "includeDependencies": true, "includeArchitecture": true, "includeApiReference": true, "maxPages": 12 },
    "ai": { "temperature": 0.3, "maxRetries": 3, "timeout": 120000, "contextChars": 120000, "concurrency": 3 }
  }
}
```

### Values when the file does not exist

As long as there is no file, the CLI uses these values without writing anything:

```json
{
  "global": { "languages": ["pt", "en", "es"], "contextPrompt": "Write clear technical documentation for this project." },
  "projects": [],
  "config": {
    "interactive": true, "autoUpdate": true, "versionControl": true, "backup": true, "overwrite": false,
    "logging": { "enabled": true, "level": "info", "outputDir": "logs" },
    "documentation": { "format": "markdown", "includeExamples": true, "includeDependencies": true, "includeArchitecture": true, "includeApiReference": true, "maxPages": 12 },
    "ai": { "temperature": 0.3, "maxRetries": 3, "timeout": 120000, "contextChars": 120000, "concurrency": 3 }
  }
}
```

### Reading and validation rules

- **Unknown sections and keys** are rejected by name. A typo never goes unnoticed.
- **Keys omitted from `config`** keep their default value. For example, `{ "config": { "overwrite": true } }` changes only `overwrite`.
- **A missing `global` section** is equivalent to the default values of `global`. A missing `projects` section is equivalent to an empty list.
- **A project's name** must be a folder name: no slash, and not `.`, `..` or empty. This is because the project's backups are stored in a folder with that name.
- **A project listed twice** is rejected.

All the problems in a file are reported at once, each under its key, so the file can be fixed in a single pass:

```text
/home/ada/.gitpagedocs/.gitpagedocsconfig cannot be used:
  - version: this section does not exist: the file has global, projects, config
  - global.languages: "de" is not a language of the site: use pt, en, es
Fix the file, or run "gitpagedocs config clear" to start again.
```

A file that is not valid JSON also stops the command, with the same guidance. `gitpagedocs config clear` works even in this case. Commands that use the settings, except `doctor`, stop at the invalid file.

### Writing

The CLI always writes all three sections, in this order, with two-space indentation. The file is replaced in a single step: a temporary draft is written next to it and then takes the place of the original. This way, a run interrupted midway leaves the previous file intact.

## How global and the project combine

On each run, the CLI builds the project's settings in three steps:

1. It starts from the default values.
2. It applies `global` on top.
3. It applies the project's entry in `projects` on top of everything.

There is one exception. `model` and `baseUrl` in `global` belong to the provider they were saved with. If the project specifies a different provider, it inherits neither of them from `global`, because the key would be sent to a different address. When one of the two sides does not specify a provider, the values are inherited normally.

```mermaid
flowchart LR
    D[Defaults] --> G[global]
    G --> P["projects entry<br/>(project = folder name<br/>or --project-name)"]
    P --> R[Settings in use]
    G -. "model and baseUrl only if the<br/>provider is the same" .-> R
```

Example: with `global` set to `{ "provider": "Ollama (local)", "model": "llama3.2", "baseUrl": "http://localhost:11434" }`, the result depends on the project's entry:

| Project entry | Result |
| --- | --- |
| none | provider `ollama`, `model` `llama3.2`, `baseUrl` `http://localhost:11434` |
| `{ "provider": "ollama", "model": "qwen" }` | provider `ollama`, `model` `qwen`, `baseUrl` inherited |
| `{ "provider": "Anthropic (Claude)" }` | provider `anthropic`, no `model` and no `baseUrl` |

Values used when neither `global` nor the project defines the key:

| Key | Value in use |
| --- | --- |
| `languages` | `["pt", "en", "es"]` |
| `paths` | `["."]`, that is, the whole project |
| `outputDir` | the `gitpagedocs` folder, unless `gitpagedocsconfig.json` declares another |
| `contextPrompt` | `Write clear technical documentation for this project.` |
| `layoutsDir` | `gitpagelayouts`, unless `gitpagedocsconfig.json` declares another |
| `publishPath` | empty: the site sits at the root of the address |

## Keys of global and of each project

The same keys apply in `global` and in each entry of `projects`. On the command line, they are written as `global.<key>` or `project.<key>`.

| Key | Type | Effect | Accepted values |
| --- | --- | --- | --- |
| `provider` | text | AI provider that writes the documentation. | Name (`Anthropic (Claude)`, `OpenAI`) or id (`anthropic`), case-insensitive. Must be one of the 14 known providers; `gitpagedocs provider` lists them all. |
| `model` | text | The provider's model. Without this key, the provider's default model is used. | Non-empty text. |
| `baseUrl` | text | Address of a provider hosted elsewhere, such as Ollama or Azure. | Starts with `http://` or `https://`. |
| `languages` | list | Languages of the pages. They are written in the first language and translated into the others. | `pt`, `en`, `es`. `pt` is Brazilian Portuguese; `br` and `pt-br` are read as `pt`. Codes are lowercased and duplicates are removed. |
| `paths` | list | What the AI reads: folders and files of the project, a GitHub folder (`https://github.com/<owner>/<repo>/tree/<branch>/<folder>`) or a web page. | At least one item, none empty. |
| `outputDir` | text | Folder of the site, or path of its `config.json`. | Non-empty text. `gitpagedocs/config.json` and `gitpagedocs` refer to the same folder. `gitpagedocs ai` writes the folder in the form `<folder>/config.json`. |
| `contextPrompt` | text | What the AI is told about the project and about the documentation wanted. | Any text. |
| `layoutsDir` | text | Folder of the local layouts. | Non-empty text. |
| `publishPath` | text | Folder of the address where the site is published: `docs` produces `https://<owner>.github.io/<repo>/docs/`. | A single folder name, made of letters, numbers, `.`, `_` and `-`. `docs/api`, `.`, `..` and `my docs` are rejected. |

## Keys of config

On the command line, these keys are written as `config.<path>`.

### General behavior

| Key | Default | Effect |
| --- | --- | --- |
| `interactive` | `true` | Asks in the terminal for whatever the command line left out. With `false`, only `setup` and `password` ask. The `-i`/`--interactive` option turns the prompts back on for a single run. |
| `autoUpdate` | `true` | Once a day, in the terminal, reports when a newer version of the CLI has been published. |
| `versionControl` | `true` | Keeps the previous versions of a generated documentation alongside the new one. |
| `backup` | `true` | Before replacing versions of the documentation, copies their folders and the site's `config.json` to `<home>/.gitpagedocs/backups/<project>/`. The five most recent copies are kept. |
| `overwrite` | `false` | Replaces an existing documentation without asking. Without a terminal, an existing documentation is replaced only with `true`. The CLI's starter documentation is replaced without asking in any case. |

### logging

| Key | Default | Effect |
| --- | --- | --- |
| `logging.enabled` | `true` | Records in the day's log file what each command wrote, published or changed, and why a command failed. No API key is recorded. |
| `logging.level` | `info` | The least important line that goes into the log. Values: `debug`, `info`, `warn`, `error`. With `debug`, every request to the provider is also recorded. |
| `logging.outputDir` | `logs` | Folder of the log files. Accepts a full path or a folder inside the CLI folder. The files are named `gitpagedocs-<yyyy-mm-dd>.log`. |

If the log cannot be written, the CLI warns once and the command continues.

### documentation

| Key | Default | Effect |
| --- | --- | --- |
| `documentation.format` | `markdown` | Format of the generated pages. `markdown` is the only accepted value. |
| `documentation.includeExamples` | `true` | Shows, with examples, how to use what is documented. |
| `documentation.includeDependencies` | `true` | Documents the project's dependencies. |
| `documentation.includeArchitecture` | `true` | Documents how the project is built, with a diagram. |
| `documentation.includeApiReference` | `true` | Documents the commands, functions and options the project offers. |
| `documentation.maxPages` | `12` | Maximum number of pages in the generated documentation. Integer from 1 to 50. |

### ai

| Key | Default | Effect | Limits |
| --- | --- | --- | --- |
| `ai.temperature` | `0.3` | How much the answers vary. Sent only to models that accept this parameter. | from 0 to 2 |
| `ai.maxRetries` | `3` | How many times a request that failed for a temporary reason is resent. | integer from 0 to 10 |
| `ai.timeout` | `120000` | Milliseconds the provider can stay silent before the request is abandoned. | integer ≥ 1000 |
| `ai.contextChars` | `120000` | Characters of the sources sent to the model in one request. Reduce it for models with a small context. | integer ≥ 4000 |
| `ai.concurrency` | `3` | Requests sent to the provider at the same time. Use `1` for a model running on your own machine. | integer from 1 to 8 |

## Commands that read and change the file

| Command | What it does |
| --- | --- |
| `gitpagedocs config` | In the terminal, opens a menu to change each setting and the location of the file. Without a terminal, prints the configuration like `config show`. |
| `gitpagedocs config show [--json]` | Shows the file and what a run in this folder uses. |
| `gitpagedocs config path [folder]` | Without an argument, prints the path of the file. With a folder, stores the file there. |
| `gitpagedocs config keys` | Lists all the keys with their meaning. |
| `gitpagedocs config get <key>` | Prints the value of a key, or `(not set)` when it is not defined. |
| `gitpagedocs config set <key> <value>` | Writes a key. |
| `gitpagedocs config clear` | Deletes the file. |
| `gitpagedocs setup` | Repeats the questions of the first run. |

The commands `gitpagedocs config languages` and `gitpagedocs config language [name] <on|off|path|add|remove> [file]` do not change `.gitpagedocsconfig`. They change `site.languages` in the site's `config.json`, described on the page "The gitpagedocs/ folder: config.json, languages, versions and pages".

### Examples

```bash
gitpagedocs config                                        # each setting, step by step
gitpagedocs config show                                   # the file and what a run in this folder uses
gitpagedocs config path ~/Documents/gitpagedocs           # stores the file in another folder
gitpagedocs config set global.provider "Anthropic (Claude)"
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
gitpagedocs config set project.outputDir docs/config.json
gitpagedocs config set config.overwrite true
gitpagedocs config get project.languages
gitpagedocs config get project.provider --project-name my-api-project
gitpagedocs config clear                                  # deletes the file
```

### How to write keys and values in get and set

**Keys.** Each key has the prefix of its section:

- `global.` for the values of all projects;
- `project.` for the entry of the current folder's project (or the one given with `--project-name`);
- `config.` for the CLI's behavior, with dots for sublevels, such as `config.ai.timeout`.

An unknown key is rejected with `Unknown setting "<key>". Run "gitpagedocs config keys" to list them.`

**Values.** The format depends on the key's type:

| Type | How to write it |
| --- | --- |
| On/off | `true`, `on`, `yes`, `false`, `off`, `no` |
| Number | the number, such as `60000` |
| List | comma-separated items: `src, tests ,https://github.com/o/r/tree/main` becomes `["src", "tests", "https://github.com/o/r/tree/main"]` |
| Choice | one of the values listed for the key |

**Removing a key.** An empty value removes a key from `global` or from a project, for example `gitpagedocs config set global.provider ""`. The keys of `config` always have a value, so an empty value is rejected.

**Writing to a new entry.** Writing a `project.*` key creates the project's entry when it does not exist yet.

**Invalid values.** A value the key does not accept is rejected before anything is written:

```text
config.ai.timeout: expected a number (got "soon").
config.ai.temperature: expected a number from 0 to 2 (got "9").
```

After writing, `set` shows the key, the value and the path of the file:

```text
  config.overwrite = true
  Saved to /home/ada/.gitpagedocs/.gitpagedocsconfig
```

### config show

`config show` prints:

1. the path of the file, with `(not created yet: the defaults are shown)` when it does not exist yet;
2. the sections `global`, `project <name>` and `config`;
3. an `In use for <project>` block with the effective values after combining: `provider`, `model`, `languages`, `paths`, `site folder` and `publish path`.

A project without an entry of its own appears as `(no settings of its own: the ones of global are used)`.

With `--json`, the output is an object `{ "file": ..., "exists": ..., "config": ... }`.

### The gitpagedocs config menu

In the terminal, the question `What do you want to configure?` offers these options:

- `Defaults of every project` (`global`)
- `This project (<name>)` (`projects`)
- `How the CLI behaves` (`config`)
- `Where the configuration is saved`
- `Show the configuration`
- `Done`

Each setting is asked in the way that suits its type:

| Setting type | Form of the question |
| --- | --- |
| On/off | confirmation |
| Choice | selection |
| `provider` | selection with the known providers and `(not set)` |
| `languages` | multiple selection of `pt`, `en`, `es` |
| Others | text, validated before writing |

In a text field of `global` or of a project, typing `-` removes the setting. Each change is written immediately.

If no file exists yet, the menu starts with the questions of the first run.

### First run and setup

The first run asks, in this order:

1. Where to store the file: `Folder where .gitpagedocsconfig is saved:`.
2. Whether the default values are set now or later: `Set the defaults of the AI documentation:` with the options `Now` or `Later`.
3. With `Now`, three more questions, all written to `global`:
   - the provider: `AI provider that writes the documentation:`, with the option `None for now`;
   - the languages: `Languages to document (the first is the main one):`;
   - the context text: `What the AI should know about the documentation you want:`.

`gitpagedocs setup` repeats these questions and requires a terminal. Without a terminal, use `gitpagedocs config set <key> <value>`.

Because `npm install -g` hides what the install scripts print, the questions appear the first time `gitpagedocs` is run. To answer them during installation, install with `--foreground-scripts`.

### config clear

`config clear` deletes the file:

- In the terminal, it asks for confirmation (`Remove <path>?`). Answering no cancels the command, which ends with exit code 130.
- With `--yes`, it deletes without asking, including a file that cannot be read.
- Without a file, it reports `There is no configuration file: nothing to clear.`

After deletion, the default values apply again until the next write.
