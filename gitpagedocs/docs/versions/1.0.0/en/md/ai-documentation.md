# Documenting a project with AI

Git Page Docs can ask an AI model to write a project's documentation. The result is a complete site, in the `gitpagedocs/` folder, which the viewer shows with no extra step. The process has three stages:

1. The model reads the file list and the main files and **plans** the pages.
2. The model **writes** each page from the files the plan assigned to it, in the first language.
3. The model **translates** each page into the other languages.

This page explains which providers and models can be used, how the API key is obtained and protected, what is read and what is left out, the request limits, and how each stage works.

## Commands that document with AI

```bash
gitpagedocs ai                       # asks for provider, model, languages, what to read and where to write
gitpagedocs document                 # writes with the saved settings
gitpagedocs document folder src/api  # documents a folder instead of the saved paths
gitpagedocs document --push          # writes and then publishes
```

- `gitpagedocs ai` asks the questions one by one, saves the answers as project settings in `.gitpagedocsconfig` and then writes the documentation. Before it asks for the key, it offers to publish, if the repository is known. Without a terminal, it writes with the settings as they are.
- `gitpagedocs document` writes with the saved settings and asks nothing about them. It only publishes with `--push`.
- Scopes replace the saved paths for that run only:
  - `document repo` or `document:repo` documents the whole project (`.`);
  - `document file <path>` or `document:file <path>` documents a file;
  - `document folder <path>` or `document:folder <path>` documents a folder.

  In the terminal, when the path is missing, the CLI asks `File to document:` or `Folder to document:`. Without a terminal, the command stops and asks for `gitpagedocs document:<file|folder> <path>`.
- The `gitpagedocs` command with no subcommand also writes with AI when the person chooses a provider and enters the key. With "No AI", or with an empty key and no environment variable of the provider, it writes the starter site.

The questions of `gitpagedocs ai`, in order:

| Question | What it sets |
| --- | --- |
| `AI provider:` | The provider (key `provider`) |
| `Model:` | The model. It is only saved when it differs from the inherited model, so that a new default keeps applying |
| `Languages (the first is the main one):` | The languages (`pt`, `en`, `es`). Pages are written in the first and translated into the others |
| `What to document (folders, files or GitHub addresses, separated by commas):` | The sources (key `paths`) |
| `Folder of the site (inside the project):` | The site folder (key `outputDir`) |
| `What the AI should know about the documentation you want:` | The request to the model (key `contextPrompt`) |

After these questions, the CLI asks for the API key, which is never saved. The section "The API key" explains how.

Before sending any request to the model, the CLI confirms what existing documentation will lose. This behavior is described in "The gitpagedocs/ folder: config.json, languages, versions and pages".

## Providers and models

The shared catalog of `@gitpagedocs/tools` brings together 14 providers. A provider can be given by id (`anthropic`) or by name (`Anthropic (Claude)`, `OpenAI`).

| Id | Provider | Default model | Key variables | Default address |
| --- | --- | --- | --- | --- |
| `openai` | OpenAI | `gpt-4o-mini` | `OPENAI_API_KEY` | `https://api.openai.com/v1` |
| `anthropic` | Anthropic | `claude-opus-5-5` | `ANTHROPIC_API_KEY`, `CLAUDE_API_KEY` | `https://api.anthropic.com/v1` |
| `gemini` | Google Gemini | `gemini-2.5-flash` | `GEMINI_API_KEY`, `GOOGLE_API_KEY` | `https://generativelanguage.googleapis.com/v1beta/models` |
| `openrouter` | OpenRouter | `openai/gpt-4o-mini` | `OPENROUTER_API_KEY` | `https://openrouter.ai/api/v1` |
| `ollama` | Ollama (local) | `llama3` | none (no key needed) | `http://localhost:11434` |
| `azure-openai` | Azure OpenAI | `gpt-4o-mini` | `AZURE_OPENAI_API_KEY` | none: set `baseUrl` |
| `mistral` | Mistral | `mistral-large-latest` | `MISTRAL_API_KEY` | `https://api.mistral.ai/v1` |
| `deepseek` | DeepSeek | `deepseek-chat` | `DEEPSEEK_API_KEY` | `https://api.deepseek.com/v1` |
| `cohere` | Cohere | `command-r-plus` | `COHERE_API_KEY` | `https://api.cohere.com/v2` |
| `groq` | Groq | `llama-3.3-70b-versatile` | `GROQ_API_KEY` | `https://api.groq.com/openai/v1` |
| `xai` | xAI Grok | `grok-2-latest` | `XAI_API_KEY` | `https://api.x.ai/v1` |
| `together` | Together AI | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | `TOGETHER_API_KEY` | `https://api.together.xyz/v1` |
| `fireworks` | Fireworks AI | `accounts/fireworks/models/llama-v3p3-70b-instruct` | `FIREWORKS_API_KEY` | `https://api.fireworks.ai/inference/v1` |
| `perplexity` | Perplexity | `sonar` | `PERPLEXITY_API_KEY` | `https://api.perplexity.ai` |

Two commands query the catalog:

```bash
gitpagedocs provider            # lists the providers with each one's default model
gitpagedocs provider anthropic  # default model, capabilities, endpoint, key and models
gitpagedocs models              # the models of all providers
gitpagedocs models gemini       # the models of one provider; the default is marked with (default)
```

The listed models are the ones in the catalog. Any other name the provider accepts can also be used.

For a provider hosted at another address, such as Ollama or Azure, set the endpoint in `baseUrl`:

```bash
gitpagedocs config set project.provider ollama
gitpagedocs config set project.baseUrl http://localhost:11434
```

### How a run's provider and model are chosen

1. **Provider:** the one from `--provider` applies and, failing that, the one from the project settings. A project without a provider asks `AI provider:` and saves the answer. Without a terminal, the command stops with the message: `run "gitpagedocs ai" in a terminal, or "gitpagedocs config set project.provider <name>"`.
2. **Model:** the one from `--model` applies, then the one saved for that same provider and, last, the provider's default model.
3. **Saved endpoint and model:** the saved `model` and `baseUrl` only apply to the provider they were saved with. A run that specifies another provider does not use them. This way, one provider's key is never sent to another's endpoint. When the person switches providers in `gitpagedocs ai`, the previous provider's model and endpoint are removed.

```bash
gitpagedocs document --provider gemini --model gemini-2.5-pro
```

## The API key

The key serves only the current run and **is never written**: not in `.gitpagedocsconfig`, not in the logs, not in the generated documentation, and not in what the command prints.

### How it is obtained

- **With a person at the terminal:** the CLI asks for the key in a masked field, on every run of an AI command (`gitpagedocs`, `ai`, `document`, `chat`). The question is `<Provider> API key:` (in `gitpagedocs`, `GitHub IA API-KEY (optional):`, which accepts an empty answer). When the provider's environment variable is set, the question ends with `(Enter uses <VARIABLE>)`, and Enter uses its value. An empty answer with no variable set receives the warning `A key is needed. It stays in memory and is never saved.`
- **Without a terminal** (CI, pipe, `--no-interactive`): the CLI reads the key from the provider's first filled variable, in the order of the table above. With none, the command stops with the message: `<Provider> needs a key: set <VARIABLE> for this run.`
- **Providers without a key**, such as Ollama, do not ask the question.

```bash
# In CI: the key comes from the run's environment
ANTHROPIC_API_KEY=... gitpagedocs document --no-interactive
```

### How it is protected

- As soon as it is obtained, the key is sealed in memory with AES-256-GCM, under a random single-use key. It is decrypted only when each request is built and when it is removed from what goes to the log and to the screen.
- The sealed object appears as `[redacted]` when converted to text, serialized to JSON or inspected. At the end, the key material is filled with zeros.
- If the provider echoes the key in an error message, the value is replaced with `[redacted]` before the message is shown.
- Every provider receives the key in a request header, never in the URL. Google Gemini receives it in `x-goog-api-key`.
- With `config.logging.level` set to `debug`, the day's log records each request to the provider, but never the key.

## Sources: what is read

The project's `paths` key lists what the model reads. Without it, the whole project is read. Each item can be:

| Item | Example | How it is read |
| --- | --- | --- |
| Project folder or file | `src`, `README.md` | From disk, relative to the project folder |
| GitHub repository, folder or file | `https://github.com/<owner>/<repo>/tree/<branch>/<folder>` | Through the GitHub API, without cloning |
| Web page | any other `http(s)://` address, GitHub issues and wikis included | Downloaded once and converted to text |

```bash
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
```

Each file is included only once, in the order of the paths that mentioned it. If nothing is found, the command stops with the message `Nothing to document was found in ...`.

### Project folders and files

- Folders are traversed in alphabetical order, and symbolic links are not followed.
- The documentation folder and the site's own layouts folder are never read.
- A file given directly is read whatever its extension, except when it holds credentials or is larger than 200,000 bytes. In those two cases, the command stops and explains why.

### GitHub repositories

The accepted addresses are:

- `https://github.com/<owner>/<repo>` for the whole repository, read on the default branch;
- `.../tree/<ref>/<folder>` for a folder;
- `.../blob/<ref>/<file>` for a file.

The branch name may contain slashes: up to four leading segments are tried as the branch.

One request to the GitHub API lists the repository. Then each file a page needs is downloaded from `raw.githubusercontent.com`. Nothing is cloned and nothing is written.

Without a token, GitHub allows 60 listings per hour. `GITHUB_TOKEN` or `GH_TOKEN` in the environment raises this limit and gives access to private repositories.

When the limit is reached, the command warns and suggests `GITHUB_TOKEN`. When the repository is too large for a single listing, a note warns that only part of it was read. In that case, list the folders one by one.

### Web pages

The page must be text: `text/*` content, JSON, XML, JavaScript, YAML or Markdown. From HTML, only the text a person reads is kept. Scripts, styles, `noscript` and `template` are removed. The result is limited to 200,000 characters.

Every request to a remote source identifies itself as `gitpagedocs-cli` and is abandoned after 30 seconds without a response.

## Sources: what is left out

This applies to what the CLI finds when it walks a folder or a repository. A file named directly is refused only because it holds credentials or, in the project, because of its size.

**Ignored folders:** `node_modules`, `.git`, `.next`, `.turbo`, `.cache`, `.venv`, `__pycache__`, `out`, `dist`, `build`, `coverage`, `prebuilt`, `vendor`, `test-results`, `playwright-report`, the documentation folder and the layouts folder.

**Lock files:** `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`, `cargo.lock`, `poetry.lock`, `composer.lock`, `gemfile.lock`, `go.sum`.

**Generated files:** those ending in `.min.js`, `.min.css`, `.map` or `.snap`.

**Large files:** those larger than 200,000 bytes.

**Files with credentials**, wherever they come from, for example `.env`, `.npmrc`, `*.pem`, `credentials.json`, `secrets.yml` and `service-account.json`.

**Files that are not text.** Only files with a known text extension (`.md`, `.json`, `.yml`, `.ts`, `.py`, `.go`, `.rs`, `.java`, `.sh`, `.sql` and others) or with extensionless names such as `Dockerfile`, `Makefile`, `LICENSE`, `README`, `Procfile` and `Justfile` are included. A file containing a null byte is discarded, and a final note reports it.

A file that cannot be read is also left out and mentioned in a note at the end of the run.

## Request limits

The limits are in `config.ai` of `.gitpagedocsconfig`:

```json
"ai": { "temperature": 0.3, "maxRetries": 3, "timeout": 120000 }
```

| Key | Effect |
| --- | --- |
| `temperature` | Temperature sent to the model, except to recent Claude models such as `claude-opus-5-5`, which do not accept one. If the provider rejects the temperature (a 400 error that mentions it), it stops being sent for the rest of the run |
| `timeout` | Milliseconds of silence a request may have. Each chunk received restarts the count. When the time runs out, the request is interrupted and may be resent |
| `maxRetries` | How many times a request that failed for a transient reason is resent |
| `contextChars` | Characters of sources a request carries |
| `concurrency` | How many pages are written or translated at the same time |

```bash
gitpagedocs config set config.ai.maxRetries 5
```

### When a request is resent

A request is resent in these cases:

- connection failure;
- status 408, 409, 425, 429 or 500 and above;
- an error the provider itself marks as transient.

The wait starts at 1 second and doubles with each failure, up to 30 seconds. It is never shorter than the time the provider asked for.

A request is not resent when:

- the provider asks for a wait longer than 120 seconds;
- the person interrupted the request;
- part of the response has already been shown on screen;
- the provider says that repeating it is of no use (`x-should-retry: false`).

A connection failure with a provider without a key, such as Ollama, appears in a line suggesting you check whether the program is running.

### How much source each request carries

- **Planning:** the file list takes up to 40% of `contextChars`. The content of the main files takes the rest.
- **Per file:** a single file takes at most one third of `contextChars`. A longer file is cut: only the beginning is sent, followed by a line warning that the file continues.
- **Minimum space:** when the remaining space drops below 500 characters, no other file is included.
- **Reading:** files are read six at a time, and each is read only once, even if several pages need it.
- **Long file list:** when the list does not fit in the space, it is summarized. The deepest folders are shown with their file count first, then the shallower ones, until the list fits.

## How the plan, the pages and the translations are generated

```mermaid
flowchart TD
    A[project paths] --> B[Source collection<br/>local, GitHub, web]
    B --> C[File list<br/>+ main files]
    C --> D[Plan: JSON with the pages]
    D -->|invalid response| D2[A new plan request]
    D2 --> E
    D --> E[Writing of each page<br/>from its sources]
    E -->|cut-off response| E2[A continuation request]
    E2 --> F
    E --> F[Translation of each page<br/>into the other languages]
    F --> G[gitpagedocs/docs/versions/&lt;version&gt;/]
```

### The plan

The model receives the file list, with each file's size, and the content of up to 12 main files. The main files are, in order of priority, those closest to the root among:

- `README`;
- the manifests `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `composer.json`, `pom.xml`, `build.gradle` and `Gemfile`;
- `ARCHITECTURE` and `CONTRIBUTING`.

The model also receives the `contextPrompt` and the options of `config.documentation`:

| Key | Effect on the plan and the pages |
| --- | --- |
| `maxPages` | Maximum number of pages. The first is always an overview |
| `includeArchitecture` | An architecture page and Mermaid diagrams where the parts fit together |
| `includeApiReference` | Reference pages: commands, options, functions, endpoints or keys |
| `includeDependencies` | What the project requires to be installed and run |
| `includeExamples` | Usage examples taken from the sources; with `false`, the pages have no examples |

The model replies with a single JSON object:

```json
{"pages":[{"slug":"overview","title":"...","description":"...","sources":["README.md","src/"]}]}
```

- **`sources`:** lists the exact paths the page will be written from. A folder ending in `/` stands for all its files.
- **`slug`:** becomes the file name. The CLI converts it to lowercase without accents, with hyphens, and appends `-2`, `-3`… when the name repeats. Without a slug, the name is `page-<n>`.
- **Excess pages:** those beyond `maxPages` are discarded.
- **Invalid response:** if the response is not a valid plan, the model receives the reason and replies once more. If it fails again, the command stops and suggests repeating the run or choosing another model with `gitpagedocs config`.

### The pages

Each page is written in the first language, from the files in its `sources`. When none of them exists, the main files are used. Up to `concurrency` pages run at the same time.

The model replies with the page's title, description and Markdown, between markers. A response that stops before the end is continued once. If it is still cut off, a note asks you to read the page and complete what is missing. An empty response counts as a failure.

A page the model refuses to write is left out, mentioned in a note, and the others continue. If no page can be written, the command fails.

### The translations

Each page is translated into each language other than the first (`pt` is Brazilian Portuguese; `br` and `pt-br` are equivalent). The translator keeps code blocks, inline code, commands, file names, addresses, identifiers and product names unchanged. Inside code, it only translates comments, placeholders and the text of diagrams. It adds nothing and removes nothing.

A page that could not be translated remains in the main language for that language, and a note says so.

### When the provider stops responding

When a request fails for good, for a reason other than refusal, the CLI stops sending requests. It gathers what has been written so far and what is missing: the unwritten pages and how many pages were not translated into each language.

- **In the terminal:** the run shows what is missing and asks `Write the documentation without it?`. The default answer is no, which cancels.
- **Without a terminal:** nothing is written, and the command stops listing what is missing. This way, incomplete documentation does not replace complete documentation.

### The result

The pages are written to `gitpagedocs/docs/versions/<version>/<language>/md/<page>.md`, along with the version's configuration. `<version>` is the version in the project's `package.json` or, failing that, `1.0.0`.

At the end, the CLI reports how many pages were written and in which languages, and shows the accumulated notes as `Note: ...`. The folder's organization and what a new write preserves are in "The gitpagedocs/ folder: config.json, languages, versions and pages".

## Talking to the same model: `gitpagedocs chat`

`chat` uses the same provider, the same model, the same sealed key and the same `config.ai` limits, except `contextChars` and `concurrency`:

```bash
gitpagedocs chat "what does this project do?"
git diff | gitpagedocs chat "review this diff"
gitpagedocs chat --project "where is the API key read?"
```

With no question and in a terminal, the command opens a conversation. The conversation commands are `/clear`, `/help` and `/exit`, and Ctrl+C interrupts a response. With `--project`, each question is sent with the closest excerpts from the text files in the current folder, the same ones `document` reads, and the sources used are printed. `--system` replaces the initial instructions given to the model.
