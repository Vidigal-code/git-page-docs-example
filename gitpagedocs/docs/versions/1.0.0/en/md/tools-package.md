# The shared @gitpagedocs/tools package

`@gitpagedocs/tools` gathers the Git Page Docs domain logic that the viewer (Next.js frontend), the CLI and the MCP server use in common. The AI provider catalog, the credential vault, the documentation password check, safe file access and the documentation prompts all live in this package. Each part exists in a single place, and each application imports from here what it uses.

The package is published as **TypeScript source code**, with no build step:

| `package.json` field | Value |
|---|---|
| `name` | `@gitpagedocs/tools` |
| `version` | `0.0.59` |
| `type` | `module` |
| `main` / `types` | `./src/index.ts` |
| `files` | `src`, `README.md` |
| `engines.node` | `>=20` |
| script | `typecheck` → `tsc --noEmit -p tsconfig.json` |

Consumers of the package must be able to run TypeScript. The CLI and the MCP use `tsx`. The frontend uses a bundler that understands TypeScript: Next.js, with `transpilePackages`.

## How the package fits into the monorepo

```mermaid
flowchart LR
  subgraph Consumers
    FE[frontend<br/>Next.js]
    CLI[cli]
    MCP[mcp]
  end
  subgraph tools["@gitpagedocs/tools"]
    PORTS[ports<br/>type contracts]
    AI[ai]
    CRYPTO[crypto]
    SEC[security]
    CACHE[cache]
    RET[retrieval]
    CFG[config / config-format]
    I18N[i18n]
    FS[filesystem]
    DOC[documentation]
    LOG[logger]
    ERR[errors]
  end
  FE -->|"web subpaths, ./ai, ./config-format, ./errors, ./i18n, ./layouts, ./ports"| tools
  CLI -->|"barrel '.', ./ai, ./config-format, ./errors, ./i18n, ./ports"| tools
  MCP -->|"barrel '.'"| tools
  AI --> PORTS
  CRYPTO --> PORTS
  SEC --> PORTS
  DOC --> FS
  DOC --> AI
  RET --> ERR
  FS --> ERR
  LOG --> PORTS
```

Consumers depend on the **ports** (interfaces in `ports/`) and not on the concrete adapters. Each one loads only the adapter it needs: the browser uses `WebCryptoService` and the CLI uses `NodeCryptoService`, and both implement the same `CryptoService` port.

## Exports by subpath

| Subpath | File | Browser-safe | Contents |
|---|---|---|---|
| `.` | `src/index.ts` | no | Full barrel: all the modules below, plus `config`, `constants`, `documentation`, `filesystem`, `logger`, `platform` and `retrieval` |
| `./ai` | `src/ai/index.ts` | yes | Catalog, registry, factory, provider adapters, credentials from the environment, legacy mapping |
| `./errors` | `src/errors/index.ts` | yes | `AppError` and subclasses |
| `./i18n` | `src/i18n/index.ts` | yes | Language bundles |
| `./config-format` | `src/config-format/index.ts` | yes | Compact configuration format |
| `./layouts` | `src/layouts/index.ts` | yes | Templates fetched from a layout index |
| `./ports` | `src/ports/index.ts` | yes (types only) | Contracts for logger, cache, crypto, security, config and ai |
| `./crypto/web` | `src/crypto/web.ts` | yes | `WebCryptoService`, `deriveDocAccessKeys`, `verifyDocAccess` |
| `./security/web` | `src/security/web.ts` | yes | Vault, password gate, `WebStorageVaultStorage`, `redactSecrets` |
| `./cache/web` | `src/cache/web-storage-cache.ts` | yes | `WebStorageCache` and `localStorage`/`sessionStorage` factories |

The subpaths marked as browser-safe contain no `node:` imports. The frontend must import **only** from them. The `.` barrel re-exports `FileVaultStorage`, `SessionSecret`, `NodeCryptoService`, `FileCache` and `FileService`, which depend on `node:fs` or `node:crypto`. For this reason the barrel is restricted to the CLI and the MCP.

```ts
import { createDefaultFactory, PROVIDER_CATALOG } from "@gitpagedocs/tools/ai";
import { EncryptedCredentialVault } from "@gitpagedocs/tools/security/web";
```

## Ports (`ports/`)

Ports are type-only contracts. Importing `@gitpagedocs/tools/ports` brings in no runtime code.

| Port | Main interfaces |
|---|---|
| `logger` | `Logger` (`debug`, `info`, `warn`, `error`, `child`), `LogSink`, `LogLevel` = `"debug" \| "info" \| "warn" \| "error"` |
| `cache` | `Cache<T>` (`get`, `set`, `has`, `delete`, `clear`), `CacheEntryOptions.ttlMs` |
| `crypto` | `CryptoService` (`sha256`, `deriveKey`, `encrypt`, `decrypt`, `mask`, `wipe`), `EncryptedPayload`, `KeyDerivationParams` |
| `security` | `CredentialVault`, `PasswordGate`, `StoredCredential`, `SensitiveOperation` |
| `config` | `ConfigLoader`, `LoadedConfig`, `ConfigExtension` = `.json`, `.js`, `.ts`, `.xml`, `.txt`, `.ini` |
| `ai` | `AIProvider`, `ProviderRegistry`, `ProviderFactory`, `ModelRegistry`, `GenerateRequest`, `GenerateResponse`, `StreamResponse`, `AiMessage`, `AiAttachment` |

The sensitive operations meant for the password gate, which no application uses today, are `generate-docs`, `update-docs`, `analyze-project`, `run-ai`, `deploy` and `run-mcp`.

## AI (`ai/`)

The AI module gives access to 14 providers through a single contract. It is data-driven and combines three patterns: Strategy, Registry and Factory. All providers are described in `PROVIDER_CATALOG`, and adding a provider means adding an entry to the catalog. There is no `switch` chain to extend.

### Provider catalog

| id | Label | Family (adapter) | Default model | Authentication | Environment variables (by priority) | Vision / Audio |
|---|---|---|---|---|---|---|
| `openai` | OpenAI | openai-compatible | `gpt-4o-mini` | `bearer` | `OPENAI_API_KEY` | yes / no |
| `anthropic` | Anthropic | anthropic | `claude-opus-5-5` | `x-api-key` | `ANTHROPIC_API_KEY`, `CLAUDE_API_KEY` | yes / no |
| `gemini` | Google Gemini | gemini | `gemini-2.5-flash` | `x-goog-api-key` | `GEMINI_API_KEY`, `GOOGLE_API_KEY` | yes / yes |
| `openrouter` | OpenRouter | openai-compatible | `openai/gpt-4o-mini` | `bearer` | `OPENROUTER_API_KEY` | yes / no |
| `ollama` | Ollama (local) | ollama | `llama3` | `none` | — | yes / no |
| `azure-openai` | Azure OpenAI | openai-compatible | `gpt-4o-mini` | `api-key-header` | `AZURE_OPENAI_API_KEY` | yes / no |
| `mistral` | Mistral | openai-compatible | `mistral-large-latest` | `bearer` | `MISTRAL_API_KEY` | no / no |
| `deepseek` | DeepSeek | openai-compatible | `deepseek-chat` | `bearer` | `DEEPSEEK_API_KEY` | no / no |
| `cohere` | Cohere | cohere | `command-r-plus` | `bearer` | `COHERE_API_KEY` | no / no |
| `groq` | Groq | openai-compatible | `llama-3.3-70b-versatile` | `bearer` | `GROQ_API_KEY` | no / no |
| `xai` | xAI Grok | openai-compatible | `grok-2-latest` | `bearer` | `XAI_API_KEY` | yes / no |
| `together` | Together AI | openai-compatible | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | `bearer` | `TOGETHER_API_KEY` | no / no |
| `fireworks` | Fireworks AI | openai-compatible | `accounts/fireworks/models/llama-v3p3-70b-instruct` | `bearer` | `FIREWORKS_API_KEY` | no / no |
| `perplexity` | Perplexity | openai-compatible | `sonar` | `bearer` | `PERPLEXITY_API_KEY` | no / no |

All providers support streaming. Each `ProviderSpec` also carries `baseUrl` and the `models` list. Ollama uses `http://localhost:11434` as its default address. Azure OpenAI has an empty `baseUrl` and `requiresBaseUrl: true`, so the full deployment address must be supplied in `ProviderConfig.baseUrl`. Without it, the call fails with `ProviderError` and the message "Azure OpenAI requires a baseUrl.".

Catalog functions: `PROVIDER_CATALOG`, `ALL_PROVIDER_IDS` and `getProviderSpec(id)`.

### Registry, factory and models

| Export | Purpose |
|---|---|
| `createDefaultRegistry(fetchImpl?)` | Creates an `InMemoryProviderRegistry` already populated with all providers in the catalog |
| `createDefaultFactory(fetchImpl?)` | Creates a `RegistryProviderFactory` over that registry; `create(id)` returns the `AIProvider` |
| `createModelRegistry()` | Creates a `CatalogModelRegistry`, with `list(providerId)` and `defaultModel(providerId)` |

The five family adapters are `OpenAiCompatibleProvider`, `AnthropicProvider`, `GeminiProvider`, `OllamaProvider` and `CohereProvider`. For tests, each one accepts an injected `fetch` (`FetchLike`). An unknown id raises `ProviderError` with the message `Unknown AI provider: <id>`.

```ts
import { createDefaultFactory, resolveApiKeyFromEnv } from "@gitpagedocs/tools/ai";

const provider = createDefaultFactory().create("anthropic");
const config = { providerId: "anthropic", model: "claude-sonnet-4-6", apiKey: resolveApiKeyFromEnv("anthropic") } as const;

for await (const delta of provider.stream({ messages: [{ role: "user", content: "Hello" }] }, config)) {
  process.stdout.write(delta);
}
```

`generate()` consumes the whole stream and returns `{ text, model }`.

### Adapter behavior

- **OpenAI-compatible**: sends the request to `<baseUrl>/chat/completions`. On Azure, the `baseUrl` itself is already the final address. The response arrives via SSE, and attached images become `image_url` parts with a `data:` URL.
- **Anthropic**: sends to `<baseUrl>/messages` with the headers `anthropic-version: 2023-06-01` and `anthropic-dangerous-direct-browser-access: true`. The second header allows the direct call from the static site. If `maxTokens` is not provided, the value used is `32000`. `temperature` is only sent to models that accept it: the `claude-3` family and versions 4.0 to 4.6. For the others, it is omitted. During streaming, empty parts indicate that the model is still working. A refusal (`stop_reason: "refusal"`) or an `error` event throws `ProviderError`. The errors `overloaded_error`, `api_error` and `rate_limit_error` are marked as `retryable`.
- **Gemini**: sends to `<baseUrl>/<model>:streamGenerateContent?alt=sse`, with the key in the `x-goog-api-key` header. Image and audio attachments are sent as `inlineData`.
- **Ollama**: sends to `<baseUrl>/api/chat`, without authentication, and receives the response as NDJSON.
- **Cohere**: sends to `<baseUrl>/chat` (Chat v2) and reads the `content-delta` events.

When the HTTP response is not successful, `ensureOk` throws `ProviderError`. The message has the form `"<Label> request failed: <status>: <reason>"`, where the reason is taken from `error.message`, `error` or `message` in the body. `details` contains `status` and, when the service provides them, `retryable` (read from the `x-should-retry` header) and `retryAfterMs` (read from `retry-after`). A provider that requires a key and does not receive one fails with `"<Label> requires an API key."`.

### Credentials from the environment and legacy ids

| Function | Effect |
|---|---|
| `resolveApiKeyFromEnv(id, env?)` | Returns the first non-empty value among the provider's `envVars` |
| `detectConfiguredProviders(env?)` | Lists the providers that have at least one key set in the environment |
| `listApiKeysFromEnv(env?)` | Lists all key values present, for use in secret redaction |
| `legacyProviderToCatalogId(s)` | Translates `claude` → `anthropic` and accepts any catalog id; any other value becomes `openai` |
| `parseLegacyProviderAndModel(s)` | Reads the `"provider:model"` form (for example, `"claude:claude-3-5-sonnet"`); without a model, uses the provider's default |

## Cryptography (`crypto/`)

Two implementations serve the `CryptoService` port:

| Class | Environment | Details |
|---|---|---|
| `NodeCryptoService` | CLI and MCP (`node:crypto`) | AES-256-GCM with the authentication tag in `authTag` |
| `WebCryptoService` | browser (SubtleCrypto), also runs on Node 22 | AES-GCM with the tag inside `ciphertext` |

Both use PBKDF2-HMAC-SHA-256 with **210,000 iterations** by default (the value can be changed in the constructor), a random 16-byte salt and a 12-byte nonce. A payload can only be decrypted by the same implementation that encrypted it. With a wrong password or tampered data, `decrypt` throws `SecurityError`. `mask(secret)` shows the first 3 and last 4 characters (`sk-…a1b2`) and returns `…` for secrets of up to 8 characters. `wipe(buffer)` zeroes the buffer. `safeHexEqual` performs a constant-time comparison and exists only on the Node side.

### Documentation password

`deriveDocAccessKeys` and `verifyDocAccess` implement the double-hash scheme used both by the CLI `password` command and by the site's password screen:

```text
privateKey = sha256(password)       // printed by the CLI, can be shared
publicKey  = sha256(privateKey)  // stored in config.json
```

`verifyDocAccess(input, publicKey, crypto)` accepts as input either the password or the private key and compares in constant time. If either side is empty, it returns `false`. The module depends only on a `{ sha256 }` service and does not import `node:crypto`, so the same code runs in the CLI and in the browser.

## Security (`security/`)

### Credential vault

`EncryptedCredentialVault(storage, crypto)` stores API keys encrypted with the local password. Plaintext is never persisted. The serialized vault has `version: 1`, a `verifier` (an encrypted sentinel that allows checking the password before use) and the `credentials` map, with one `EncryptedPayload` per provider.

| Method | Effect |
|---|---|
| `isInitialized()` | Indicates whether a saved vault exists |
| `initialize(password)` | Creates the empty vault; if it already exists, throws `SecurityError` |
| `unlock(password)` | Returns `true` if the password is correct |
| `setCredential` / `getCredential` / `removeCredential` | Require the correct password; otherwise throw "Incorrect vault password." |
| `listProviders()` | Lists the saved ids without asking for the password |
| `reset()` | Deletes the entire vault without asking for the password; used to recover from a forgotten password |

Persistence is defined by the `VaultStorage` interface (`load`, `save`, `clear`):

- `FileVaultStorage(path)` keeps the vault on disk; today only the tests use it. It writes the file with mode `0o600` and creates the directory if needed.
- `WebStorageVaultStorage(storage, key = "gitpagedocs:vault")` is used by the site and writes to a single entry: in memory by default, in `sessionStorage` with `aiChatEraseOnLock: false`.

### Password gate

`SessionPasswordGate` implements `PasswordGate.authorize(operation)`. On the first run, it initializes the vault with the entered password. On subsequent runs, it checks the password. The options are:

| Option | Default | Effect |
|---|---|---|
| `vault` | — | The `CredentialVault` to use |
| `prompt` | — | Function that asks for the password and receives `{ operation, firstRun, attempt }` |
| `maxAttempts` | `3` | Number of attempts before throwing `SecurityError` |
| `cacheForSession` | `true` | Keeps the verified password for the duration of the process; `reset()` discards it |

### In-memory secrets and redaction

- `SessionSecret.seal(text)` keeps a secret sealed with AES-256-GCM under a random single-use key. `reveal()` decrypts the value on each call. `destroy()` zeroes all the material, and a later `reveal()` throws `SecurityError`. `toString()`, `toJSON()` and `util.inspect` show only `[redacted]`. It exists only on the Node side.
- `redactSecrets(text, secrets)` replaces each known secret with `[redacted]`, starting with the longest ones. It is used for error messages, log lines and tool results.

The `./security/web` subpath excludes `FileVaultStorage` and `SessionSecret`.

## Cache (`cache/`)

Three strategies implement the same `Cache<T>` port, all with optional expiration via `ttlMs`:

| Class | Storage | Notes |
|---|---|---|
| `MemoryCache(clock?)` | In-memory `Map` | Default strategy for hot, ephemeral data |
| `FileCache(path, now?)` | A JSON file | Persists between CLI and MCP runs; the file is loaded on demand and rewritten on every change; read failures raise `CacheError` |
| `WebStorageCache(storage, prefix = "gpd:cache:", now?)` | Web Storage | `clear()` removes only the keys with the prefix |

The factories `createLocalStorageCache(storage, prefix?)` (prefix `gpd:local:`) and `createSessionStorageCache(storage, prefix?)` (prefix `gpd:session:`) receive a `WebStorageLike` object, such as `window.localStorage` or `window.sessionStorage`.

```ts
import { MemoryCache } from "@gitpagedocs/tools";

const cache = new MemoryCache<string>();
await cache.set("key", "value", { ttlMs: 60_000 });
```

## Retrieval (`retrieval/`)

The retrieval module picks the project excerpts most relevant to a question, so that the model answers based on the code rather than from memory. It uses no model, no network and no stored index: ranking is computed in memory.

| Export | Purpose |
|---|---|
| `tokenize(text)` | Lowercases and splits identifiers (`resolveApiKey`, `from_env`, `HTTPServer`) into words; discards terms shorter than 2 characters |
| `chunkDocument(doc, options?)` | Cuts the document into chunks that respect line breaks; default `maxChars` `DEFAULT_CHUNK_CHARS = 1600` and overlap `DEFAULT_OVERLAP_LINES = 3` |
| `Bm25Index(chunks)` | Okapi BM25 ranking (`K1 = 1.5`, `B = 0.75`) over the words and the file path |
| `retrieveContext(docs, question, options?)` | Selects the best chunks that fit in `maxChars` (default `DEFAULT_CONTEXT_CHARS = 24000`) and orders them by file and line; if no term matches, uses the beginning of the documents |
| `buildGroundedPrompt(question, docs, options?)` | Builds the `Question: … Project excerpts: …` prompt and returns the sources used |
| `formatSource(source)` | Formats the source as `path:start-end` |
| `GROUNDED_ANSWER_SYSTEM` | System instruction: answer only from the excerpts, cite the paths and admit when the answer is not in them |

Each context chunk comes under a header in the format `--- path (lines start-end) ---`.

## Configuration (`config/`, `config-format/`, `i18n/`)

`GitPageDocsConfigLoader` (and the ready-made instance `defaultConfigLoader`) finds and loads the project's `gitpagedocs/config` configuration file:

- `resolveConfigPath(cwd)` returns the first existing `gitpagedocs/config.<ext>`.
- `loadGitPageDocsConfig(cwd)` returns `{ config, sourcePath, extension }`. If no file exists, it throws `ConfigurationError` listing the expected names.

Handling depends on the format:

| Extension | Handling |
|---|---|
| `.json` | Read with `JSON.parse` |
| `.js`, `.ts` | Dynamically imported; uses the `default` export or the module namespace |
| `.xml`, `.txt`, `.ini` | Read as data |

Files referenced in `extends` are merged into the configuration. They are always read as data and never executed.

`config-format/` is browser-safe and handles the compact form of the configuration. It exports `compactSiteIcons` / `expandSiteIcons` for site icons and `applyRouteDefaults` / `factorRouteDefaults` for the values that routes inherit. The keys these formats produce are described on the page "The gitpagedocs/ folder: config.json, languages, versions and pages".

`i18n/` is also browser-safe and handles language bundles: the `site.languages` keys in `config.json` and the `langs/<language>.json` files. It exports `loadConfigLanguageBundles`, `applyLanguageBundles` (which merges the bundles into `site.langmenu` and `translations`), `filterEnabledLanguages` and `splitLanguageBundles` (used by the generator).

## File system (`filesystem/`)

`FileService(root)` is the file surface used by the MCP and, in the CLI, by `docs`. Paths are resolved from the root and cannot leave it. Containment is checked twice: on the lexical path and on the canonical path, after resolving symbolic links. On writes, existing parent directories are validated before the file is created, and the target cannot be a symbolic link. Concurrent path substitutions still require the file system boundaries to be trusted.

| Method | Defaults |
|---|---|
| `list(dir = ".", { recursive, maxEntries })` | `recursive: false`, `maxEntries: 2000`; directories end with `/` |
| `read(path, maxBytes = 512000)` | A file larger than the limit raises `ValidationError` |
| `write(path, content)` | Creates missing directories |
| `readTextFiles(dir, { maxFiles, maxFileBytes })` | `maxFiles: 1000`, `maxFileBytes: 128000` |
| `search(query, { extension, maxResults, maxFileBytes })` | `maxResults: 200`, `maxFileBytes: 512000`; returns `{ file, line, text }` with the text truncated to 240 characters |

The directories ignored during listing are `node_modules`, `.git`, `.next`, `out`, `dist`, `prebuilt`, `.turbo` and `coverage`. By default, search considers the extensions `.md`, `.markdown`, `.mdx`, `.txt`, `.json`, `.yml`, `.yaml`, `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.css`, `.scss`, `.htm`, `.html`, `.svg` and `.toml`.

`isProtectedPath(path, "read" | "write")` defines the refused paths. The comparison ignores letter case, alternate data streams (`name:stream`) and trailing dots or spaces in the name.

| Refused for | Paths |
|---|---|
| reading and writing | `.git/`; `.env` and `.env.*` (except `.env.example`, `.env.sample` and `.env.template`); `.npmrc`, `.netrc`, `.pypirc`, `id_rsa`, `id_dsa`, `id_ecdsa`, `id_ed25519`; extensions `.pem`, `.key`, `.p12`, `.pfx`, `.jks`, `.keystore`; `credentials`, `secrets` or `service-account` with a `.json`, `.yml`/`.yaml`, `.toml` or `.ini` extension |
| writing only | `.github/workflows/` |

## Documentation (`documentation/`)

`DocumentationService(provider, config)` centralizes the documentation prompts used by the MCP. `buildRequest(input)` combines a base instruction with an instruction specific to the requested kind and uses `temperature: 0.2` and `maxTokens: 4000`. `generate(input)` returns the produced text.

The kinds accepted in `kind` are `readme`, `changelog`, `release-notes`, `api`, `architecture`, `database`, `documentation`, `update`, `analyze-repository`, `analyze-project`, `analyze-source` and `validate`.

`patchManagedRegion(existing, generated)` rewrites only the region between the markers below and preserves the manual content outside it:

```markdown
<!-- gitpagedocs:start -->
generated content
<!-- gitpagedocs:end -->
```

If the file has no markers, the block is appended at the end. The operation is idempotent. `DocUpdater(fileService)` applies this patch to files through `updateManagedFile(path, generated)` and `updateManagedFiles([...])`, which return `{ path, replaced, changed }`. The file is only rewritten when `changed` is `true`.

## Logger (`logger/`)

`createLogger({ level, sink, baseFields })` creates a level-filtered logger. The default level is `info` and the order is `debug` < `info` < `warn` < `error`. `child(fields)` creates a derived logger that adds fixed fields to each record. There are two ready-made sinks:

- `ConsoleSink`, the default, writes `[level] message` to the console, always with redaction applied.
- `NullSink` discards everything and is used for tests and silent runs.

Redaction (`redact`, `redactFields`, `REDACTED = "[REDACTED]"`) masks in two ways:

- the values of keys whose name contains `api_key`/`api-key`/`apikey`, `secret`, `token`, `password`, `passwd`, `authorization`, `bearer` or `x-api-key`;
- token-like values in any text: the prefixes `sk`, `pk`, `gsk`, `xai`, `or`, `hf`, `ghp`, `gho`, `github_pat` and `AIza`, or opaque sequences of 32 characters or more.

The masked value keeps the first 3 and last 4 characters. Values of up to 8 characters become `[REDACTED]`.

```ts
import { createLogger } from "@gitpagedocs/tools";

const log = createLogger({ level: "debug" }).child({ comando: "generate" });
log.info("Chamando provedor", { apiKey: process.env.OPENAI_API_KEY });
```

## Errors (`errors/`)

Every domain error, except `ConfigModuleError`, which extends `Error`, extends `AppError` and carries a stable `code` and secret-free `details`. The original cause is preserved in `cause`.

| Class | `code` |
|---|---|
| `AppError` | `APP_ERROR` |
| `ValidationError` | `VALIDATION_ERROR` |
| `ProviderError` | `PROVIDER_ERROR` |
| `ConfigurationError` | `CONFIGURATION_ERROR` |
| `DocumentationError` | `DOCUMENTATION_ERROR` |
| `RepositoryError` | `REPOSITORY_ERROR` |
| `SecurityError` | `SECURITY_ERROR` |
| `CacheError` | `CACHE_ERROR` |

`isAppError(value)` identifies these errors. `toErrorMessage(thrown)` extracts a message from any thrown value: the message of an `Error`, the string itself, or the JSON form of the value.

## Package tests

Unit, integration and E2E tests live in `tools/tests/**` and run with Vitest. Smoke tests live in `tools/smoke/**`. Run them from the repository root:

```bash
npx vitest run
npm run smoke:all
```

To type-check the package alone, use the `typecheck` script in `tools/package.json`. The full monorepo testing workflow and version publishing are covered on the page "Development, testing and release publishing".
