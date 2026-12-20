# O pacote compartilhado @gitpagedocs/tools

`@gitpagedocs/tools` reúne a lógica de domínio do Git Page Docs que o visualizador (frontend Next.js), o CLI e o servidor MCP usam em comum. O catálogo de provedores de IA, o cofre de credenciais, a verificação da senha da documentação, o acesso seguro a arquivos e os prompts de documentação ficam todos neste pacote. Cada parte existe em um único lugar, e cada aplicação importa daqui o que usa.

O pacote é publicado como **código-fonte TypeScript**, sem etapa de compilação:

| Campo do `package.json` | Valor |
|---|---|
| `name` | `@gitpagedocs/tools` |
| `version` | `0.0.59` |
| `type` | `module` |
| `main` / `types` | `./src/index.ts` |
| `files` | `src`, `README.md` |
| `engines.node` | `>=20` |
| script | `typecheck` → `tsc --noEmit -p tsconfig.json` |

Quem consome o pacote precisa saber executar TypeScript. O CLI e o MCP usam `tsx`. O frontend usa um bundler que entende TypeScript: o Next.js, com `transpilePackages`.

## Como o pacote se encaixa no monorepo

```mermaid
flowchart LR
  subgraph Consumidores
    FE[frontend<br/>Next.js]
    CLI[cli]
    MCP[mcp]
  end
  subgraph tools["@gitpagedocs/tools"]
    PORTS[ports<br/>contratos de tipo]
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
  FE -->|"subcaminhos web, ./ai, ./config-format, ./errors, ./i18n, ./layouts, ./ports"| tools
  CLI -->|"barril '.', ./ai, ./config-format, ./errors, ./i18n, ./ports"| tools
  MCP -->|"barril '.'"| tools
  AI --> PORTS
  CRYPTO --> PORTS
  SEC --> PORTS
  DOC --> FS
  DOC --> AI
  RET --> ERR
  FS --> ERR
  LOG --> PORTS
```

Os consumidores dependem das **portas** (interfaces em `ports/`) e não dos adaptadores concretos. Cada um carrega apenas o adaptador de que precisa: o navegador usa `WebCryptoService` e o CLI usa `NodeCryptoService`, e os dois implementam a mesma porta `CryptoService`.

## Exportações por subcaminho

| Subcaminho | Arquivo | Seguro para o navegador | Conteúdo |
|---|---|---|---|
| `.` | `src/index.ts` | não | Barril completo: todos os módulos abaixo, mais `config`, `constants`, `documentation`, `filesystem`, `logger`, `platform` e `retrieval` |
| `./ai` | `src/ai/index.ts` | sim | Catálogo, registro, fábrica, adaptadores de provedor, credenciais por ambiente, mapeamento legado |
| `./errors` | `src/errors/index.ts` | sim | `AppError` e subclasses |
| `./i18n` | `src/i18n/index.ts` | sim | Pacotes de idioma |
| `./config-format` | `src/config-format/index.ts` | sim | Formato compacto de configuração |
| `./layouts` | `src/layouts/index.ts` | sim | Modelos obtidos de um índice de layouts |
| `./ports` | `src/ports/index.ts` | sim (só tipos) | Contratos de logger, cache, crypto, security, config e ai |
| `./crypto/web` | `src/crypto/web.ts` | sim | `WebCryptoService`, `deriveDocAccessKeys`, `verifyDocAccess` |
| `./security/web` | `src/security/web.ts` | sim | Cofre, portão de senha, `WebStorageVaultStorage`, `redactSecrets` |
| `./cache/web` | `src/cache/web-storage-cache.ts` | sim | `WebStorageCache` e fábricas de `localStorage`/`sessionStorage` |

Nos subcaminhos marcados como seguros para o navegador não há nenhuma importação `node:`. O frontend deve importar **apenas** deles. O barril `.` reexporta `FileVaultStorage`, `SessionSecret`, `NodeCryptoService`, `FileCache` e `FileService`, que dependem de `node:fs` ou `node:crypto`. Por isso o barril fica restrito ao CLI e ao MCP.

```ts
import { createDefaultFactory, PROVIDER_CATALOG } from "@gitpagedocs/tools/ai";
import { EncryptedCredentialVault } from "@gitpagedocs/tools/security/web";
```

## Portas (`ports/`)

As portas são contratos apenas de tipo. Importar `@gitpagedocs/tools/ports` não traz código de execução.

| Porta | Interfaces principais |
|---|---|
| `logger` | `Logger` (`debug`, `info`, `warn`, `error`, `child`), `LogSink`, `LogLevel` = `"debug" \| "info" \| "warn" \| "error"` |
| `cache` | `Cache<T>` (`get`, `set`, `has`, `delete`, `clear`), `CacheEntryOptions.ttlMs` |
| `crypto` | `CryptoService` (`sha256`, `deriveKey`, `encrypt`, `decrypt`, `mask`, `wipe`), `EncryptedPayload`, `KeyDerivationParams` |
| `security` | `CredentialVault`, `PasswordGate`, `StoredCredential`, `SensitiveOperation` |
| `config` | `ConfigLoader`, `LoadedConfig`, `ConfigExtension` = `.json`, `.js`, `.ts`, `.xml`, `.txt`, `.ini` |
| `ai` | `AIProvider`, `ProviderRegistry`, `ProviderFactory`, `ModelRegistry`, `GenerateRequest`, `GenerateResponse`, `StreamResponse`, `AiMessage`, `AiAttachment` |

As operações sensíveis previstas para o portão de senha, hoje sem uso nas aplicações, são `generate-docs`, `update-docs`, `analyze-project`, `run-ai`, `deploy` e `run-mcp`.

## IA (`ai/`)

O módulo de IA dá acesso a 14 provedores por um único contrato. Ele é guiado por dados e combina três padrões: Strategy, Registry e Factory. Todos os provedores são descritos em `PROVIDER_CATALOG`, e acrescentar um provedor significa acrescentar uma entrada ao catálogo. Não há cadeia de `switch` para estender.

### Catálogo de provedores

| id | Rótulo | Família (adaptador) | Modelo padrão | Autenticação | Variáveis de ambiente (por prioridade) | Visão / Áudio |
|---|---|---|---|---|---|---|
| `openai` | OpenAI | openai-compatible | `gpt-4o-mini` | `bearer` | `OPENAI_API_KEY` | sim / não |
| `anthropic` | Anthropic | anthropic | `claude-opus-5-5` | `x-api-key` | `ANTHROPIC_API_KEY`, `CLAUDE_API_KEY` | sim / não |
| `gemini` | Google Gemini | gemini | `gemini-2.5-flash` | `x-goog-api-key` | `GEMINI_API_KEY`, `GOOGLE_API_KEY` | sim / sim |
| `openrouter` | OpenRouter | openai-compatible | `openai/gpt-4o-mini` | `bearer` | `OPENROUTER_API_KEY` | sim / não |
| `ollama` | Ollama (local) | ollama | `llama3` | `none` | — | sim / não |
| `azure-openai` | Azure OpenAI | openai-compatible | `gpt-4o-mini` | `api-key-header` | `AZURE_OPENAI_API_KEY` | sim / não |
| `mistral` | Mistral | openai-compatible | `mistral-large-latest` | `bearer` | `MISTRAL_API_KEY` | não / não |
| `deepseek` | DeepSeek | openai-compatible | `deepseek-chat` | `bearer` | `DEEPSEEK_API_KEY` | não / não |
| `cohere` | Cohere | cohere | `command-r-plus` | `bearer` | `COHERE_API_KEY` | não / não |
| `groq` | Groq | openai-compatible | `llama-3.3-70b-versatile` | `bearer` | `GROQ_API_KEY` | não / não |
| `xai` | xAI Grok | openai-compatible | `grok-2-latest` | `bearer` | `XAI_API_KEY` | sim / não |
| `together` | Together AI | openai-compatible | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | `bearer` | `TOGETHER_API_KEY` | não / não |
| `fireworks` | Fireworks AI | openai-compatible | `accounts/fireworks/models/llama-v3p3-70b-instruct` | `bearer` | `FIREWORKS_API_KEY` | não / não |
| `perplexity` | Perplexity | openai-compatible | `sonar` | `bearer` | `PERPLEXITY_API_KEY` | não / não |

Todos os provedores suportam streaming. Cada `ProviderSpec` traz ainda `baseUrl` e a lista `models`. O Ollama usa `http://localhost:11434` como endereço padrão. O Azure OpenAI tem `baseUrl` vazio e `requiresBaseUrl: true`, então o endereço completo da implantação precisa vir em `ProviderConfig.baseUrl`. Sem ele, a chamada falha com `ProviderError` e a mensagem "Azure OpenAI requires a baseUrl.".

Funções do catálogo: `PROVIDER_CATALOG`, `ALL_PROVIDER_IDS` e `getProviderSpec(id)`.

### Registro, fábrica e modelos

| Exportação | Função |
|---|---|
| `createDefaultRegistry(fetchImpl?)` | Cria um `InMemoryProviderRegistry` já preenchido com todos os provedores do catálogo |
| `createDefaultFactory(fetchImpl?)` | Cria um `RegistryProviderFactory` sobre esse registro; `create(id)` devolve o `AIProvider` |
| `createModelRegistry()` | Cria um `CatalogModelRegistry`, com `list(providerId)` e `defaultModel(providerId)` |

Os cinco adaptadores de família são `OpenAiCompatibleProvider`, `AnthropicProvider`, `GeminiProvider`, `OllamaProvider` e `CohereProvider`. Para testes, cada um aceita um `fetch` injetado (`FetchLike`). Um id desconhecido gera `ProviderError` com a mensagem `Unknown AI provider: <id>`.

```ts
import { createDefaultFactory, resolveApiKeyFromEnv } from "@gitpagedocs/tools/ai";

const provider = createDefaultFactory().create("anthropic");
const config = { providerId: "anthropic", model: "claude-sonnet-4-6", apiKey: resolveApiKeyFromEnv("anthropic") } as const;

for await (const delta of provider.stream({ messages: [{ role: "user", content: "Olá" }] }, config)) {
  process.stdout.write(delta);
}
```

`generate()` consome o fluxo inteiro e devolve `{ text, model }`.

### Comportamento dos adaptadores

- **OpenAI-compatível**: envia a requisição para `<baseUrl>/chat/completions`. No Azure, o próprio `baseUrl` já é o endereço final. A resposta chega por SSE, e as imagens anexadas viram partes `image_url` com URL `data:`.
- **Anthropic**: envia para `<baseUrl>/messages` com os cabeçalhos `anthropic-version: 2023-06-01` e `anthropic-dangerous-direct-browser-access: true`. Esse segundo cabeçalho permite a chamada direta a partir do site estático. Se `maxTokens` não for informado, o valor usado é `32000`. A `temperature` só é enviada aos modelos que a aceitam: a família `claude-3` e as versões 4.0 a 4.6. Para os demais, ela é omitida. Durante o streaming, partes vazias indicam que o modelo ainda está trabalhando. Uma recusa (`stop_reason: "refusal"`) ou um evento `error` lançam `ProviderError`. Os erros `overloaded_error`, `api_error` e `rate_limit_error` são marcados como `retryable`.
- **Gemini**: envia para `<baseUrl>/<modelo>:streamGenerateContent?alt=sse`, com a chave no cabeçalho `x-goog-api-key`. Os anexos de imagem e de áudio vão como `inlineData`.
- **Ollama**: envia para `<baseUrl>/api/chat`, sem autenticação, e recebe a resposta em NDJSON.
- **Cohere**: envia para `<baseUrl>/chat` (Chat v2) e lê os eventos `content-delta`.

Quando a resposta HTTP não é bem-sucedida, `ensureOk` lança `ProviderError`. A mensagem tem a forma `"<Rótulo> request failed: <status>: <motivo>"`, em que o motivo é tirado de `error.message`, `error` ou `message` do corpo. Em `details` vão `status` e, quando o serviço os informa, `retryable` (lido do cabeçalho `x-should-retry`) e `retryAfterMs` (lido de `retry-after`). Um provedor que exige chave e não a recebe falha com `"<Rótulo> requires an API key."`.

### Credenciais por ambiente e ids legados

| Função | Efeito |
|---|---|
| `resolveApiKeyFromEnv(id, env?)` | Devolve o primeiro valor não vazio entre as `envVars` do provedor |
| `detectConfiguredProviders(env?)` | Lista os provedores que têm ao menos uma chave definida no ambiente |
| `listApiKeysFromEnv(env?)` | Lista todos os valores de chave presentes, para usar na redação de segredos |
| `legacyProviderToCatalogId(s)` | Traduz `claude` → `anthropic` e aceita qualquer id do catálogo; qualquer outro valor vira `openai` |
| `parseLegacyProviderAndModel(s)` | Lê a forma `"provedor:modelo"` (por exemplo, `"claude:claude-3-5-sonnet"`); sem modelo, usa o padrão do provedor |

## Criptografia (`crypto/`)

Duas implementações atendem à porta `CryptoService`:

| Classe | Ambiente | Detalhes |
|---|---|---|
| `NodeCryptoService` | CLI e MCP (`node:crypto`) | AES-256-GCM com a tag de autenticação em `authTag` |
| `WebCryptoService` | navegador (SubtleCrypto), também roda no Node 22 | AES-GCM com a tag dentro do `ciphertext` |

As duas usam PBKDF2-HMAC-SHA-256 com **210 000 iterações** por padrão (o valor pode ser mudado no construtor), sal aleatório de 16 bytes e nonce de 12 bytes. Um payload só é decifrado pela mesma implementação que o cifrou. Com senha errada ou dados adulterados, `decrypt` lança `SecurityError`. `mask(segredo)` mostra os 3 primeiros e os 4 últimos caracteres (`sk-…a1b2`) e devolve `…` para segredos de até 8 caracteres. `wipe(buffer)` zera o buffer. `safeHexEqual` faz comparação em tempo constante e só existe no lado Node.

### Senha da documentação

`deriveDocAccessKeys` e `verifyDocAccess` implementam o esquema de duplo hash usado tanto pelo comando `password` do CLI quanto pela tela de senha do site:

```text
privateKey = sha256(senha)       // impresso pelo CLI, pode ser compartilhado
publicKey  = sha256(privateKey)  // gravado em config.json
```

`verifyDocAccess(entrada, publicKey, crypto)` aceita como entrada tanto a senha quanto a chave privada e compara em tempo constante. Se qualquer um dos lados estiver vazio, devolve `false`. O módulo depende apenas de um serviço `{ sha256 }` e não importa `node:crypto`, então o mesmo código roda no CLI e no navegador.

## Segurança (`security/`)

### Cofre de credenciais

`EncryptedCredentialVault(storage, crypto)` guarda as chaves de API cifradas com a senha local. O texto puro nunca é persistido. O cofre serializado tem `version: 1`, um `verifier` (uma sentinela cifrada que permite conferir a senha antes do uso) e o mapa `credentials`, com um `EncryptedPayload` por provedor.

| Método | Efeito |
|---|---|
| `isInitialized()` | Indica se existe um cofre salvo |
| `initialize(senha)` | Cria o cofre vazio; se ele já existir, lança `SecurityError` |
| `unlock(senha)` | Devolve `true` se a senha estiver correta |
| `setCredential` / `getCredential` / `removeCredential` | Exigem a senha correta; caso contrário lançam "Incorrect vault password." |
| `listProviders()` | Lista os ids salvos sem pedir senha |
| `reset()` | Apaga o cofre inteiro sem pedir senha; serve para recuperação de senha esquecida |

A persistência é definida pela interface `VaultStorage` (`load`, `save`, `clear`):

- `FileVaultStorage(caminho)` grava o cofre em disco; hoje, só os testes o usam. Grava o arquivo com modo `0o600` e cria o diretório se necessário.
- `WebStorageVaultStorage(storage, chave = "gitpagedocs:vault")` é usado pelo site e grava em uma única entrada: em memória por padrão, em `sessionStorage` com `aiChatEraseOnLock: false`.

### Portão de senha

`SessionPasswordGate` implementa `PasswordGate.authorize(operacao)`. Na primeira execução, ele inicializa o cofre com a senha digitada. Nas seguintes, confere a senha. As opções são:

| Opção | Padrão | Efeito |
|---|---|---|
| `vault` | — | O `CredentialVault` a usar |
| `prompt` | — | Função que pede a senha e recebe `{ operation, firstRun, attempt }` |
| `maxAttempts` | `3` | Número de tentativas antes de lançar `SecurityError` |
| `cacheForSession` | `true` | Guarda a senha conferida durante o processo; `reset()` a descarta |

### Segredos em memória e redação

- `SessionSecret.seal(texto)` mantém um segredo selado com AES-256-GCM sob uma chave aleatória de uso único. `reveal()` decifra o valor a cada chamada. `destroy()` zera todo o material, e um `reveal()` posterior lança `SecurityError`. `toString()`, `toJSON()` e `util.inspect` mostram apenas `[redacted]`. Só existe no lado Node.
- `redactSecrets(texto, segredos)` troca cada segredo conhecido por `[redacted]`, começando pelos mais longos. Serve para mensagens de erro, linhas de log e resultados de ferramentas.

O subcaminho `./security/web` exclui `FileVaultStorage` e `SessionSecret`.

## Cache (`cache/`)

Três estratégias implementam a mesma porta `Cache<T>`, todas com expiração opcional por `ttlMs`:

| Classe | Armazenamento | Observação |
|---|---|---|
| `MemoryCache(clock?)` | `Map` em memória | Estratégia padrão para dados quentes e efêmeros |
| `FileCache(caminho, now?)` | Um arquivo JSON | Persiste entre execuções do CLI e do MCP; o arquivo é carregado sob demanda e regravado a cada mudança; falhas de leitura geram `CacheError` |
| `WebStorageCache(storage, prefixo = "gpd:cache:", now?)` | Web Storage | `clear()` remove apenas as chaves com o prefixo |

As fábricas `createLocalStorageCache(storage, prefixo?)` (prefixo `gpd:local:`) e `createSessionStorageCache(storage, prefixo?)` (prefixo `gpd:session:`) recebem um objeto `WebStorageLike`, como `window.localStorage` ou `window.sessionStorage`.

```ts
import { MemoryCache } from "@gitpagedocs/tools";

const cache = new MemoryCache<string>();
await cache.set("chave", "valor", { ttlMs: 60_000 });
```

## Recuperação (`retrieval/`)

O módulo de recuperação escolhe os trechos do projeto mais relevantes para uma pergunta, para que o modelo responda com base no código e não de memória. Ele não usa modelo, rede nem índice gravado: a classificação é calculada em memória.

| Exportação | Função |
|---|---|
| `tokenize(texto)` | Converte para minúsculas e quebra identificadores (`resolveApiKey`, `from_env`, `HTTPServer`) em palavras; descarta termos com menos de 2 caracteres |
| `chunkDocument(doc, opções?)` | Corta o documento em trechos que respeitam as quebras de linha; `maxChars` padrão `DEFAULT_CHUNK_CHARS = 1600` e sobreposição `DEFAULT_OVERLAP_LINES = 3` |
| `Bm25Index(chunks)` | Classificação Okapi BM25 (`K1 = 1.5`, `B = 0.75`) sobre as palavras e o caminho do arquivo |
| `retrieveContext(docs, pergunta, opções?)` | Seleciona os melhores trechos que cabem em `maxChars` (padrão `DEFAULT_CONTEXT_CHARS = 24000`) e os ordena por arquivo e linha; se nenhum termo coincidir, usa o início dos documentos |
| `buildGroundedPrompt(pergunta, docs, opções?)` | Monta o prompt `Question: … Project excerpts: …` e devolve as fontes usadas |
| `formatSource(fonte)` | Formata a fonte como `caminho:início-fim` |
| `GROUNDED_ANSWER_SYSTEM` | Instrução de sistema: responder só com os trechos, citar os caminhos e admitir quando a resposta não está neles |

Cada trecho do contexto vem sob um cabeçalho no formato `--- caminho (lines início-fim) ---`.

## Configuração (`config/`, `config-format/`, `i18n/`)

`GitPageDocsConfigLoader` (e a instância pronta `defaultConfigLoader`) encontra e carrega o arquivo de configuração `gitpagedocs/config` do projeto:

- `resolveConfigPath(cwd)` devolve o primeiro `gitpagedocs/config.<ext>` existente.
- `loadGitPageDocsConfig(cwd)` devolve `{ config, sourcePath, extension }`. Se nenhum arquivo existir, lança `ConfigurationError` listando os nomes esperados.

O tratamento depende do formato:

| Extensão | Tratamento |
|---|---|
| `.json` | Lido com `JSON.parse` |
| `.js`, `.ts` | Importado dinamicamente; usa o `default` ou o namespace do módulo |
| `.xml`, `.txt`, `.ini` | Lido como dados |

Os arquivos citados em `extends` são juntados à configuração. Eles são sempre lidos como dados e nunca executados.

`config-format/` é seguro para o navegador e cuida da forma compacta da configuração. Exporta `compactSiteIcons` / `expandSiteIcons` para os ícones do site e `applyRouteDefaults` / `factorRouteDefaults` para os valores que as rotas herdam. As chaves que esses formatos produzem estão descritas na página "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

`i18n/` também é seguro para o navegador e trata os pacotes de idioma: as chaves `site.languages` em `config.json` e os arquivos `langs/<idioma>.json`. Exporta `loadConfigLanguageBundles`, `applyLanguageBundles` (que junta os pacotes em `site.langmenu` e `translations`), `filterEnabledLanguages` e `splitLanguageBundles` (usada pelo gerador).

## Sistema de arquivos (`filesystem/`)

`FileService(raiz)` é a superfície de arquivos usada pelo MCP e, no CLI, por `docs`. Os caminhos são resolvidos a partir da raiz e não podem sair dela. A contenção é verificada duas vezes: no caminho léxico e no caminho canônico, depois de resolver links simbólicos. Nas escritas, os diretórios pais que já existem são validados antes de criar o arquivo, e o destino não pode ser um link simbólico. Substituições concorrentes de caminho ainda exigem que as fronteiras do sistema de arquivos sejam confiáveis.

| Método | Padrões |
|---|---|
| `list(dir = ".", { recursive, maxEntries })` | `recursive: false`, `maxEntries: 2000`; diretórios terminam com `/` |
| `read(caminho, maxBytes = 512000)` | Um arquivo maior que o limite gera `ValidationError` |
| `write(caminho, conteúdo)` | Cria os diretórios que faltam |
| `readTextFiles(dir, { maxFiles, maxFileBytes })` | `maxFiles: 1000`, `maxFileBytes: 128000` |
| `search(consulta, { extension, maxResults, maxFileBytes })` | `maxResults: 200`, `maxFileBytes: 512000`; devolve `{ file, line, text }` com o texto cortado em 240 caracteres |

Os diretórios ignorados na listagem são `node_modules`, `.git`, `.next`, `out`, `dist`, `prebuilt`, `.turbo` e `coverage`. A busca considera, por padrão, as extensões `.md`, `.markdown`, `.mdx`, `.txt`, `.json`, `.yml`, `.yaml`, `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.css`, `.scss`, `.htm`, `.html`, `.svg` e `.toml`.

`isProtectedPath(caminho, "read" | "write")` define os caminhos recusados. A comparação ignora maiúsculas e minúsculas, fluxos alternativos (`nome:fluxo`) e pontos ou espaços no fim do nome.

| Recusado para | Caminhos |
|---|---|
| leitura e escrita | `.git/`; `.env` e `.env.*` (exceto `.env.example`, `.env.sample` e `.env.template`); `.npmrc`, `.netrc`, `.pypirc`, `id_rsa`, `id_dsa`, `id_ecdsa`, `id_ed25519`; extensões `.pem`, `.key`, `.p12`, `.pfx`, `.jks`, `.keystore`; `credentials`, `secrets` ou `service-account` com extensão `.json`, `.yml`/`.yaml`, `.toml` ou `.ini` |
| somente escrita | `.github/workflows/` |

## Documentação (`documentation/`)

`DocumentationService(provider, config)` concentra os prompts de documentação usados pelo MCP. `buildRequest(input)` combina uma instrução base com uma instrução própria do tipo pedido e usa `temperature: 0.2` e `maxTokens: 4000`. `generate(input)` devolve o texto produzido.

Os tipos aceitos em `kind` são `readme`, `changelog`, `release-notes`, `api`, `architecture`, `database`, `documentation`, `update`, `analyze-repository`, `analyze-project`, `analyze-source` e `validate`.

`patchManagedRegion(existente, gerado)` reescreve apenas a região entre os marcadores abaixo e preserva o conteúdo manual fora dela:

```markdown
<!-- gitpagedocs:start -->
conteúdo gerado
<!-- gitpagedocs:end -->
```

Se o arquivo não tiver marcadores, o bloco é anexado ao fim. A operação é idempotente. `DocUpdater(fileService)` aplica esse patch a arquivos por meio de `updateManagedFile(caminho, gerado)` e `updateManagedFiles([...])`, que devolvem `{ path, replaced, changed }`. O arquivo só é regravado quando `changed` é `true`.

## Logger (`logger/`)

`createLogger({ level, sink, baseFields })` cria um logger filtrado por nível. O nível padrão é `info` e a ordem é `debug` < `info` < `warn` < `error`. `child(campos)` cria um logger derivado que acrescenta campos fixos a cada registro. Há dois destinos prontos:

- `ConsoleSink`, o padrão, escreve `[nível] mensagem` no console, sempre com a redação aplicada.
- `NullSink` descarta tudo e serve para testes e execuções silenciosas.

A redação (`redact`, `redactFields`, `REDACTED = "[REDACTED]"`) mascara de duas formas:

- os valores de chaves cujo nome contém `api_key`/`api-key`/`apikey`, `secret`, `token`, `password`, `passwd`, `authorization`, `bearer` ou `x-api-key`;
- os valores com cara de token em qualquer texto: prefixos `sk`, `pk`, `gsk`, `xai`, `or`, `hf`, `ghp`, `gho`, `github_pat` e `AIza`, ou sequências opacas de 32 caracteres ou mais.

O valor mascarado mantém os 3 primeiros e os 4 últimos caracteres. Valores de até 8 caracteres viram `[REDACTED]`.

```ts
import { createLogger } from "@gitpagedocs/tools";

const log = createLogger({ level: "debug" }).child({ comando: "generate" });
log.info("Chamando provedor", { apiKey: process.env.OPENAI_API_KEY });
```

## Erros (`errors/`)

Todo erro de domínio, menos `ConfigModuleError`, que estende `Error`, estende `AppError` e traz um `code` estável e `details` sem segredos. A causa original é preservada em `cause`.

| Classe | `code` |
|---|---|
| `AppError` | `APP_ERROR` |
| `ValidationError` | `VALIDATION_ERROR` |
| `ProviderError` | `PROVIDER_ERROR` |
| `ConfigurationError` | `CONFIGURATION_ERROR` |
| `DocumentationError` | `DOCUMENTATION_ERROR` |
| `RepositoryError` | `REPOSITORY_ERROR` |
| `SecurityError` | `SECURITY_ERROR` |
| `CacheError` | `CACHE_ERROR` |

`isAppError(valor)` identifica esses erros. `toErrorMessage(lançado)` extrai uma mensagem de qualquer valor lançado: a mensagem de um `Error`, a própria string ou a forma JSON do valor.

## Testes do pacote

Os testes unitários, de integração e E2E ficam em `tools/tests/**` e rodam com Vitest. Os autotestes ficam em `tools/smoke/**`. Execute-os a partir da raiz do repositório:

```bash
npx vitest run
npm run smoke:all
```

Para checar os tipos apenas do pacote, use o script `typecheck` de `tools/package.json`. O fluxo completo de testes do monorepo e a publicação de versões estão na página "Desenvolvimento, testes e publicação de versões".
