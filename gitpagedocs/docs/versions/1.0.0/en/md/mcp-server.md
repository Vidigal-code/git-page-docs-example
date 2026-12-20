# MCP server and its tools

The Git Page Docs MCP server (package `@gitpagedocs/mcp`) lets an AI assistant compatible with the Model Context Protocol work on your project. The assistant lists, reads, searches and writes files. It also generates documentation with an AI provider and queries read-only resources, such as the repository tree and the Git Page Docs configuration.

The server exposes **22 tools** and **7 resources** and communicates over **stdio**. The MCP client (for example, VS Code) starts it as a child process. The server does not open an HTTP port and does not keep running in the background. To clients, it identifies itself with the name `gitpagedocs-mcp` and with the version of the published package.

## How the parts fit together

The server's tools and resources do little work on their own. File system, configuration and provider calls live in the shared package `@gitpagedocs/tools`.

```mermaid
flowchart LR
    Cliente["MCP client<br/>(e.g.: VS Code)"] -- "JSON-RPC via stdio" --> Servidor["gitpagedocs-mcp<br/>(@gitpagedocs/mcp)"]
    Servidor --> FS["File tools<br/>list_files, read_file, write_file, search_project"]
    Servidor --> IA["AI tools<br/>list_ai_*, configure_ai_provider, ask_ai"]
    Servidor --> Docs["Generators and analyzers<br/>generate_*, analyze_*, validate_docs, update_documentation"]
    Servidor --> Rec["Retrieval<br/>retrieve_context, ask_project"]
    Servidor --> Recursos["project:// resources"]
    FS & IA & Docs & Rec & Recursos --> Tools["@gitpagedocs/tools"]
    Tools --> Projeto[("Project folder<br/>(working directory)")]
    Tools --> Provedor["AI provider<br/>(key read from the environment)"]
```

The project root is always the **process's working directory**. The MCP command does not accept `--root` or `--cwd`. To change the root, configure the working directory in the client.

## Install and start

The server is started by the CLI. To start it this way, use Node.js 22.12 or later. The server package on its own declares Node.js 20 or later. `@gitpagedocs/mcp` has no `bin` command of its own on npm: the supported executable entry point is the published CLI.

Install the CLI in the project. The installation includes the server and the TypeScript runtime it needs:

```bash
npm install --save-dev @gitpagedocs/cli
```

Ways to start it:

```bash
# with the CLI installed globally
gitpagedocs mcp start

# one-off run, without installing
npx --yes @gitpagedocs/cli mcp start

# in a checkout of the Git Page Docs source code
node --import tsx mcp/src/bin.ts
```

In the checkout, the direct entry point is `mcp/src/bin.ts`, not `index.ts`.

After `mcp start`, the terminal waits for JSON-RPC messages. Text typed on standard input is not treated as a chat command. The stdout channel is reserved for JSON-RPC. Startup failure messages go to stderr with the prefix `[gitpagedocs-mcp] failed to start:` (through the CLI, `Error:`), and the process exits with code 1.

## Configure the client

In VS Code, create `.vscode/mcp.json` at the project root:

```json
{
  "servers": {
    "gitpagedocs": {
      "type": "stdio",
      "command": "node",
      "args": [
        "${workspaceFolder}/node_modules/@gitpagedocs/cli/index.mjs",
        "mcp",
        "start"
      ],
      "cwd": "${workspaceFolder}"
    }
  }
}
```

To test the connection:

1. Open the client's MCP server controls, start GitPageDocs and list its tools and resources.
2. Call `list_files` with `{"path":".","recursive":false}`.
3. Read the `project://readme` resource.

None of these operations needs a provider key.

The server does not show its own confirmation prompts before writing files or calling a provider. Configure tool permissions in the MCP client.

## Configure the AI provider

### Keys in the environment

The server reads credentials from the **environment of its own process**, at the moment it builds each provider call. It never stores the key, never writes it to the project and never returns it to the client. If a provider echoes the key in an error message, it is replaced with `[redacted]` before it reaches the client.

The server **does not load `.env` automatically**. To inject the variables, use the MCP client's protected inputs or secrets feature. Never put real keys in a configuration that goes into the repository. After changing the environment, restart the MCP process.

| Provider | Environment variables |
| --- | --- |
| `openai` | `OPENAI_API_KEY` |
| `anthropic` | `ANTHROPIC_API_KEY` or `CLAUDE_API_KEY` |
| `gemini` | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `ollama` | `OLLAMA_BASE_URL` (optional) |
| `azure-openai` | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_BASE_URL` |
| `mistral` | `MISTRAL_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |
| `cohere` | `COHERE_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `xai` | `XAI_API_KEY` |
| `together` | `TOGETHER_API_KEY` |
| `fireworks` | `FIREWORKS_API_KEY` |
| `perplexity` | `PERPLEXITY_API_KEY` |

Ollama does not require an API key. The local service and the chosen model must be available. `OLLAMA_BASE_URL` is optional.

For Azure OpenAI, `AZURE_OPENAI_BASE_URL` is the full URL of the chat operation, including the deployment and, when required, the API version parameter.

When the provider requires a key and none is set, the tool fails with an error that names the variables:

```text
PROVIDER_ERROR: No API key for <provider>. Set OPENAI_API_KEY in the environment.
```

### Choosing the provider and model

There are two ways to choose the project's default provider. The first is the `configure_ai_provider` tool. The second is the `.gitpagedocs-mcp.json` file at the project root:

```json
{"provider":"ollama","model":"llama3"}
```

Only `provider` and `model` are written to this file. The reading rules are:

- **File missing or not valid JSON:** the default provider is `openai`.
- **Readable JSON with an unknown provider or the wrong shape:** the tool fails with `.gitpagedocs-mcp.json does not name a supported AI provider. Run configure_ai_provider again.`. The server does not switch to another provider on its own.

The provider and model for each call are chosen in this order:

| Value | Order of choice |
| --- | --- |
| Provider | tool's `provider` argument → `.gitpagedocs-mcp.json` → `openai` |
| Model | tool's `model` argument → saved `model` → provider's default model in the catalog |

The model lists come from the catalog built into the package. They do not confirm whether the model is available on the service at that moment.

### Call timeout

A provider call that goes **300 seconds** without the complete response ends with an error:

```text
PROVIDER_ERROR: The AI provider did not answer within 300s. Raise GITPAGEDOCS_AI_TIMEOUT_MS for slow local models.
```

For slow local models, set `GITPAGEDOCS_AI_TIMEOUT_MS` in the server's environment. The value is an integer number of milliseconds between 1 and 3,600,000 (one hour). A value outside this range or that is not an integer makes the server use the default of 300,000.

## Tool reference

In the tables, `?` marks an optional argument. Paths and contents are strings relative to the project root, and `recursive` is a boolean. Provider identifiers must come from the catalog.

A successful call returns text. A failed call returns `isError: true` and text in the format `CODE: message`, for example `VALIDATION_ERROR: Path escapes the project root` or `REPOSITORY_ERROR: File not found`. Invalid arguments come back as `MCP error -32602: …`.

### Project files

These tools are confined to the project root.

| Tool | Arguments | Behavior |
| --- | --- | --- |
| `list_files` | `path?, recursive?` | Lists files and folders. The default is the root, without recursion. Returns a JSON array, with folders ending in `/` (e.g.: `"src/"`). Repository internals do not appear. |
| `read_file` | `path` | Reads a UTF-8 text file. |
| `write_file` | `path, content` | Writes the whole file and creates any missing folders. Responds `Wrote <path>`. |
| `search_project` | `query, extension?` | Searches for a substring, case-insensitively. `extension` restricts the search to files ending with the given value (e.g.: `".ts"`). Returns a JSON array of `{file, line, text}`. A query made only of spaces is rejected. |

Example response from `search_project` with `{"query":"ANSWER_TWICE","extension":".ts"}`:

```json
[{"file":"src/index.ts","line":2,"text":"export const ANSWER_TWICE = answer * 2;"}]
```

### Catalog and AI provider

| Tool | Arguments | Behavior |
| --- | --- | --- |
| `list_ai_providers` | — | Lists the 14 providers with `id`, `label`, `defaultModel` and `capabilities`. |
| `list_ai_models` | `provider?` | Lists the catalog models for one provider, or for all of them when `provider` is omitted, in the format `{provider, models}`. |
| `configure_ai_provider` | `provider, model?` | Writes `.gitpagedocs-mcp.json` and responds, for example, `Default provider set to gemini (gemini-x).` |
| `ask_ai` | `prompt, provider?, model?, system?` | Sends a single question, with no conversation history. `system` is an optional system instruction. Returns the provider's response. |

### Context retrieval

| Tool | Arguments | Behavior |
| --- | --- | --- |
| `retrieve_context` | `query, maxChars?` | Returns the excerpts from the text files most relevant to the query, with path and line range. Does not call a provider. In addition to the text, returns structured content `{context, sources}`, in which each source has `path`, `startLine` and `endLine`. If no term matches, returns the beginning of the files; with no readable text, responds `No matching project text was found.` |
| `ask_project` | `question, provider?, model?` | Retrieves the relevant excerpts and sends them to the provider together with the question. The response ends with a `Sources:` section listing the sources used. |

Retrieval happens entirely in memory:

- **Reading:** up to 1,000 text files, each at most 128,000 bytes.
- **Excerpts:** files are split into excerpts of about 1,600 characters.
- **Ranking:** excerpts are ranked by the relevance of their terms to the question (BM25).

Nothing is indexed on disk and no embeddings service is called. The default context is 24,000 characters. `maxChars` accepts 200 to 200,000.

### Documentation generators and analyzers

All of them accept `provider?` to switch the provider for that call. Each one builds a different context from the project:

| Tool | Arguments | Context sent to the provider |
| --- | --- | --- |
| `generate_documentation` | `path, provider?` | The given file, to generate developer documentation |
| `generate_api_docs` | `path, provider?` | The given file, to describe its API |
| `generate_database_docs` | `path, provider?` | The given file, to describe its data models |
| `analyze_source_code` | `path, provider?` | The given file: responsibilities, problems and suggestions |
| `generate_readme` | `provider?` | Repository tree and `package.json` |
| `generate_architecture_docs` | `provider?` | Repository tree |
| `analyze_repository` | `provider?` | Repository tree |
| `analyze_project` | `provider?` | Repository tree and `package.json` |
| `generate_changelog` | `provider?` | Up to 80 commits (`git log --oneline`). Without git history, uses the repository tree. |
| `generate_release_notes` | `provider?` | The same context as the changelog |
| `validate_docs` | `provider?` | The project's collected Markdown documents, for review |
| `update_documentation` | `path, instructions?, provider?` | The file's current content and the instructions. Generates and writes a managed region. |

The `generate_*` and `analyze_*` generators, `ask_ai` and `validate_docs` **return text and save nothing**. `validate_docs` asks the provider for a review. It is not a deterministic link check.

Only three tools write files: `write_file`, `configure_ai_provider` and `update_documentation`.

`update_documentation` works with a managed region:

- **Delimitation:** the region lies between `<!-- gitpagedocs:start -->` and `<!-- gitpagedocs:end -->`. All text outside it is preserved.
- **Existing region:** if the file already has a valid pair of markers, the tool replaces the content between them.
- **No region or no file:** if there is no valid pair, or if the file does not exist yet, the tool appends a new region.

The response indicates which of the two cases occurred:

```text
Updated docs/new.md (appended managed region).
```

## Resource reference

Resources are read-only and use the `project://` scheme.

| URI | Type | Content |
| --- | --- | --- |
| `project://structure` | `text/plain` | Recursive tree of the project, starting with `Project files:` |
| `project://docs` | `text/markdown` | Collected Markdown documents, each with the header `### <path>` |
| `project://config` | `application/json` | `{sourcePath, config}`: the resolved Git Page Docs configuration and the file it came from |
| `project://repository` | `text/plain` | A `package.json:` line and the content of the file, empty when the file does not exist |
| `project://readme` | `text/markdown` | `README.md` |
| `project://ai/providers` | `application/json` | Provider catalog (`id`, `label`, `defaultModel`) |
| `project://ai/models` | `application/json` | Catalog models per provider |

When a resource cannot be read, the read does not fail. The returned content starts with `Unavailable: ` followed by the reason. This happens, for example, with `project://readme` when there is no `README.md`.

Loading `project://config` may import a configuration written in JavaScript or TypeScript. The keys of this configuration are described in "The gitpagedocs/ folder: config.json, languages, versions and pages".

## Example workflow

1. Read `project://structure` and `project://readme`.
2. Call `list_ai_providers` and `list_ai_models` and choose the provider and model with `configure_ai_provider`.
3. Call `generate_api_docs` with `{"path":"src/index.ts"}` and review the returned draft.
4. Save the approved text with `write_file`. To maintain a managed region, use `update_documentation`:

```json
{"path":"docs/api.md","instructions":"Document the public API in English."}
```

The generation step sends the project content selected for the call to the configured provider.

## Limits

**Inputs.** Every input is validated before any work begins.

| Input | Limit |
| --- | --- |
| `provider` | Must be in the catalog. Values such as `constructor`, `__proto__` or nonexistent names are rejected. |
| `model` | Up to 200 characters, only letters, digits and `. : / @ _ -` (e.g.: `ft:gpt-4o-mini:org/custom_1.0`) |
| `path` | Up to 1,024 characters |
| `query` | Up to 500 characters |
| `extension` | Up to 32 characters |
| `prompt`, `system` and `instructions` | Up to 200,000 characters |
| `question` (`ask_project`) | From 1 to 4,000 characters |
| `content` (`write_file`) | Up to 2,000,000 characters |
| `maxChars` | Integer from 200 to 200,000 |

**Reading and collection.**

- **File reading:** up to 512,000 bytes.
- **Listing:** up to 2,000 entries. The trees collected for the generators and for `project://structure` have up to 400 entries.
- **Search:** up to 5,000 entries, 200 results and 240 characters per matched line.
- **Collected documentation** (`validate_docs` and `project://docs`): the first 40 `.md`, `.markdown` or `.mdx` files among up to 2,000 entries. Files larger than 40,000 bytes are skipped.
- **File and Markdown context:** limited to 24,000 characters. The excess is cut and marked with `…[truncated]`. This is not a global prompt limit: the tree, `package.json`, an existing document or the user's question may add content, depending on the tool.
- **Folders ignored in listings:** build and dependency folders, such as `node_modules`, `.git`, `.next`, `out`, `dist`, `prebuilt`, `.turbo` and `coverage`. `.gitignore` is **not** interpreted, so other files ignored by git remain visible.

## File system protections

**Protected paths.** `read_file`, `search_project` and every tool that reads file content refuse these paths:

- `.git/`;
- `.env` and `.env.*`, except `.env.example`, `.env.sample` and `.env.template`;
- `.npmrc`, `.netrc` and `.pypirc`;
- private SSH keys: `id_rsa`, `id_dsa`, `id_ecdsa` and `id_ed25519`;
- data files with credential names, such as `credentials.json`, `secrets.yml` and `service-account.json`;
- files ending in `.pem`, `.key`, `.p12`, `.pfx`, `.jks` or `.keystore`.

The content of these files is never returned or sent to a provider. A search for the text of a secret inside `.env` returns `[]`.

`write_file` and `update_documentation` refuse the same paths and also `.github/workflows/`. The names of these files may still appear in a listing.

**Root containment.** The tools check both the written path and the canonical path on disk:

- Paths such as `../outside.txt` fail with `VALIDATION_ERROR: Path escapes the project root`.
- Reads and listings reject symbolic links and junctions that point outside the root.
- Before creating folders, writes validate the nearest existing parent. They also reject a symbolic link at the destination, even if it points to an internal file.
- `update_documentation` performs these checks before contacting the provider, except the ones for `.github/workflows/` and for a symbolic link at the destination, which are made only on writing.
- Search skips linked files whose content cannot be read safely.

These checks apply to links that already exist when the request is handled. They are not an operating system sandbox against another process swapping paths at the same time. Run the server only on trusted projects, with appropriate file permissions, and choose the content you want to expose.

## When something goes wrong

- **Tool failure:** comes back with `isError: true` and a message prefixed by the code (`PROVIDER_ERROR`, `VALIDATION_ERROR`, `REPOSITORY_ERROR`...).
- **Resource unavailable:** comes back as `Unavailable: ...`.
- **The server does not start:** check the client's stderr log. stdout is reserved for JSON-RPC.
- **File tools work, but generation fails:** check the provider selection in `.gitpagedocs-mcp.json`, the credentials in the process environment (remember that `.env` is not loaded), model availability and connectivity to the service.
- **A local model times out:** increase `GITPAGEDOCS_AI_TIMEOUT_MS` and restart the MCP process.

## Validate the server in a checkout

At the root of the Git Page Docs repository:

```bash
pnpm run smoke:mcp
pnpm exec vitest run mcp/tests
```

The smoke test connects a real MCP client to the server and checks the 22 tools and the 7 resources. It runs first at the repository root, without keys, and then in a temporary project with a deterministic provider. The Vitest tests cover the full surface, input validation and file system containment. The overall testing workflow of the monorepo is in "Development, testing and publishing releases".
