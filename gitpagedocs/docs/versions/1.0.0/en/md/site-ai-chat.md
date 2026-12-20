# AI chat on the site and the /ai console

The Git Page Docs viewer lets the reader talk with an AI model without leaving the documentation. There are two surfaces for this:

- **The chat drawer**: a side panel opened by the chat button in the documentation sidebar. The text of the open page goes along as context for the conversation.
- **The `/ai` console**: a page of its own on the site, for example `https://vidigal-code.github.io/git-page-docs/ai`. There you choose the provider, the model and the key, test the connection and send messages.

The provider key can be kept in two places:

1. **In the reader's browser**, stored in a vault encrypted with a **local password**. The key is never written in plain text and is only decrypted at the moment of each request.
2. **On a server of your own**, configured in `site.aiChatServer`. In this case no key reaches the browser and the reader is recognized by your site's login, with a JWT.

```mermaid
flowchart LR
  Leitor[Reader] --> Gaveta[Chat drawer]
  Leitor --> Console["/ai console"]
  Gaveta --> Escolha{site.aiChatServer?}
  Console -- without aiChatServer --> Cofre
  Escolha -- no --> Cofre["Encrypted vault<br/>(local password)"]
  Cofre -- key decrypted per request --> Provedor[AI provider]
  Escolha -- yes --> Servidor["Your server<br/>(JWT)"]
  Servidor -- server key --> Provedor
```

## Configuration: the `site.aiChat*` keys

The chat is configured in the `site` object of `gitpagedocs/config.json`. The full structure of that file is in "The gitpagedocs/ folder: config.json, languages, versions and pages".

| Key | Default | Effect |
| --- | --- | --- |
| `aiChatEnabled` | `true` (any value other than `false`) | Shows the chat button in the sidebar and mounts the drawer |
| `aiChatAutoLockSeconds` | `10` | Seconds without activity before the chat is erased, or locked when `aiChatEraseOnLock` is `false`. `0` turns the lock off |
| `aiChatEraseOnLock` | `true` (any value other than `false`) | The end of the idle time erases all conversations, attachments, keys, the password and the chosen provider. The vault lives only in the page's memory, so reloading the page also erases it |
| `aiChatServer` | not defined | A server of your own that answers the chat. No provider key reaches the browser |

Example with one minute of tolerance and the vault kept in the tab:

```json
{ "site": { "aiChatEnabled": true, "aiChatAutoLockSeconds": 60, "aiChatEraseOnLock": false } }
```

The value of `aiChatAutoLockSeconds` is treated as untrusted input:

- a numeric string such as `"60"` is converted to a number;
- a value that is not a finite number, or that is negative, falls back to the default `10`;
- fractional values are rounded.

## Drawer providers and models

The drawer's selector offers four providers. Each one uses the shared catalog from `@gitpagedocs/tools`, described in "The shared @gitpagedocs/tools package":

| Provider in the drawer | Catalog id | Default model |
| --- | --- | --- |
| OpenAI | `openai` | `gpt-4o-mini` |
| Anthropic Claude | `anthropic` | `claude-opus-5-5` |
| Google Gemini | `gemini` | `gemini-2.5-flash` |
| Ollama | `ollama` | `llama3` |

The selector lists all the models in each provider's catalog, with the default model first. Each option appears in the format `Provider · Model`, for example `OpenAI · GPT-4o mini`, `Anthropic Claude · Sonnet 4.6`, `Google Gemini · 2.5 Flash` or `Ollama · Llama 3`.

- **Provider name**: comes from the `langmenu` keys `aiChatProviderOpenAI`, `aiChatProviderClaude`, `aiChatProviderGemini` and `aiChatProviderOllama`. Old values that included the model in parentheses, such as `OpenAI (GPT-4o-mini)`, are displayed without that suffix.
- **Model name**: comes from the catalog.
- **Model removed from the catalog**: a saved model that the catalog no longer lists is replaced by the provider's default. When sending, Ollama model names are not rewritten, because it serves whatever the user downloaded locally.
- **Availability**: the catalog does not check whether the provider still offers the model.
- **Ollama**: needs no key and uses the address `http://localhost:11434` by default.
- **Selector appearance**: it is the same dropdown list as the language and theme selectors, painted by the active theme.

**Attachments.** A message can carry files, sent to the provider in base64:

- `audio/*` files become audio attachments; all others become images;
- only Gemini receives audio;
- when another AI answers a conversation that had audio, the audio attachments are removed from the history sent to it.

## The encrypted vault and the local password

Without `site.aiChatServer`, the drawer and the `/ai` console store keys in a vault protected by a password that only the reader knows. It works like this:

1. **Creation**: the first password typed creates the vault. From then on, only that password opens it.
2. **Key derivation**: the password derives an AES-256-GCM key via PBKDF2-HMAC-SHA-256, with 210,000 iterations and a random 16-byte salt. Each encryption also uses a random 12-byte IV.
3. **Password verification**: the vault encrypts a fixed verification value. A wrong password is detected before any key is decrypted.
4. **Encrypted content**: each provider key is encrypted separately. Conversations are encrypted too, in the `gitpagedocs:conversations` entry of the same vault. If the browser's storage runs out of space, conversations are saved without attachments.
5. **Key use**: the key is decrypted only when each question is sent and never stays in the page state.

The **names** of saved providers are kept in plain text. The key values are not.

**Where the vault lives.** It depends on `aiChatEraseOnLock`:

| `aiChatEraseOnLock` | Where the vault lives | When it disappears |
| --- | --- | --- |
| `true` (default) | In the page's memory | At the end of the idle time, on reload or when the page is closed |
| `false` | In the tab's `sessionStorage`, under the key `gitpagedocs:vault` | When the tab or the browser is closed |

Earlier versions stored the vault in `localStorage`. That old record is only removed with `aiChatEraseOnLock: false`, when the chat is opened.

**Forgot your password?** The **Reset password** button, below the password button, erases the entire vault: keys, conversations and password verifier. After that, the reader creates a new password. In the `/ai` console, the same role is played by the link *Forgot password? Reset (erases saved keys)*.

```mermaid
stateDiagram-v2
  [*] --> loading
  loading --> create: no vault
  loading --> locked: vault exists
  create --> unlocked: first password creates the vault
  locked --> unlocked: correct password
  unlocked --> locked: padlock, or idle time with aiChatEraseOnLock false
  unlocked --> create: idle time with aiChatEraseOnLock true
  locked --> create: Reset password
```

## Inactivity lock

**What counts as activity.** Any pointer, key, mouse wheel or touch event inside the drawer.

**Countdown.** Near the end of the timeout, a **centered modal** shows a countdown in the chosen language:

- normally it appears ten seconds before the limit;
- if the limit is shorter than twenty seconds, it takes up the second half of the timeout.

The modal has two buttons. One keeps the session. The other ends the session immediately, which also happens when the countdown reaches zero. While the modal is open, other interactions do not renew the timeout: only the keep-session button does.

**When the clock runs.**

- With `aiChatEraseOnLock: true`, the clock runs while there is something to erase: a conversation, or a key that is saved or merely typed with the chat unlocked. This also applies with the drawer closed. A password alone does not start the clock, to give the reader time to go get the key.
- With `aiChatEraseOnLock: false`, the clock only runs with the drawer open and unlocked.
- In both cases, the clock stops while a response is arriving.
- After the computer hibernates, the first movement already ends the session if the timeout has passed.

**What happens at the end of the timeout.**

- **`aiChatEraseOnLock: true`**: erases everything the chat stores and notifies the reader.
- **`aiChatEraseOnLock: false`**: only discards the password from memory. Keys and conversations remain encrypted in the tab's `sessionStorage`, and the password screen appears again.

**The padlock.** It locks without erasing, whatever the value of `aiChatEraseOnLock`. Keys and conversations are encrypted with the password, which the page forgets, and come back when the password is typed again. A locked chat is not erased by the idle time.

**The `/ai` console.** It follows the same rule. It shows *The conversation and the key will be erased in Ns.* with the **Keep using** button. With `aiChatEraseOnLock: false`, the console does not lock.

**Modal accessibility.**

- It traps focus: Tab and Shift+Tab cycle through the buttons, and Escape cancels.
- It hides everything behind it.
- It follows the active theme, light or dark, and adapts down to phone widths.

**Modal text.** It comes from `langmenu`:

- `aiChatAutoLockTitle`;
- `aiChatAutoLockDesc`, with the `{seconds}` placeholder;
- `aiChatAutoLockConfirmBtn`;
- `aiChatAutoLockCancelBtn`;
- the `aiChatAutoErase*` keys, used when the idle time erases.

## Conversations, history and one AI per conversation

**Tabs and drafts.** Each conversation has its own tab and draft. A conversation keeps receiving its response while another one is being read. Closing an empty tab discards it. Closing a tab with messages sends it to the history.

**History.**

- Lists conversations grouped by the day of the last message: today, yesterday or the full date in the page's language.
- It is paginated and has a search, which finds the conversations in which all the typed words appear. Results go from most recent to oldest.
- Lets you open or delete each conversation.
- Each conversation's title is the beginning of the first question, up to 60 characters.
- It lasts for the session: it stays in the page's memory, or encrypted in the tab when `aiChatEraseOnLock` is `false`.

**One AI per conversation.**

- The settings apply the provider and model to all conversations or only to the current conversation.
- The **gear** on each tab and each history item changes that conversation's AI at any time, or gives it back the AI used by all.
- The AI that answers receives the entire conversation, including what another AI said.
- The message box shows which AI will answer.

**Other behaviors.**

- **Sanitized responses**: before being displayed, responses are stripped of scripts, forms, frames and images.
- **Drawer width**: 400 px by default, between 300 and 800 px. Adjust it by dragging the left edge or with the arrow keys on the handle, 24 px per press.
- **Help tab**: the button with an exclamation mark in the header opens the **"How to use and risks"** tab, which can be read before a password exists. It explains the vault and per-request decryption, and provides a step-by-step guide, the flow events and the risks that remain. Its text comes from the `langmenu` keys `aiChatInfo*`, with one list item per line; `{seconds}` shows the value of `aiChatAutoLockSeconds`.
- **Button colors**: buttons in the primary color use the derived token `--primary-foreground`, and native controls follow `--color-scheme`. Both are computed from the layout's palette.

## Errors and retries

This section is about the drawer. The `/ai` console tries once and shows the error in English.

**Transient failures.** The HTTP codes `408`, `425`, `429`, `500`, `502`, `503` and `504` lead to up to 3 attempts in total, waiting 600 ms and then 1.2 s. Only an attempt that failed entirely is repeated: if part of the response has already reached the reader, there is no new attempt, so the text is not duplicated.

**Error messages.** The final error appears in the response itself as an ordinary sentence, never as a code in brackets. The sentence comes from `langmenu`:

| Situation | Key |
| --- | --- |
| Network or CORS failure | `aiChatErrorNetwork`; with `aiChatServer`, `aiChatServerErrorNetwork` |
| 401 or 403, or locked vault with no key for the provider | `aiChatError401`; with `aiChatServer`, `aiChatServerError401` |
| 429 | `aiChatError429` |
| 500 or higher | `aiChatError500` |
| Other errors | `aiChatErrorGeneric` |

Every error message ends with `aiChatRetryHint`, which by default is *Try again!*.

**Interrupted response.** If the response stops arriving midway, the request is cancelled and the network notice is appended to the text.

## The `/ai` console

The console is a simple page, in the viewer's default palette, for configuring access and talking directly with the provider.

**Unlocking.** On the first visit, the console asks *Create a local password to encrypt your API keys.*. On later visits, with `aiChatEraseOnLock: false`, it asks *Enter your local password to unlock.*.

**Once unlocked**, the console shows:

- **Provider**: provider selection.
- **Model**: free text field.
- **API key (stored encrypted)**: masked field for the key.
- **Save key**: saves the key encrypted in the vault.
- **Test connection**: tests the connection with the provider.
- A message area with the **Send** button.

**With your own server.** When the site has `site.aiChatServer`, the console does not ask for a key and shows only: *This site answers through its own server: no API key is needed. Use the assistant inside the documentation.*

## Your own server with JWT

With `site.aiChatServer`, the chat talks to your server instead of the AI provider:

- the provider key stays on the server;
- nobody needs to enter a key;
- the reader is recognized by your site's login.

```json
{ "site": { "aiChatServer": { "url": "https://ai.example.com/v1", "loginUrl": "https://login.example.com" } } }
```

| Key | Effect |
| --- | --- |
| `url` | Base address of the server. The chat sends to `<url>/chat/completions`. Must be `https`, or `http` on `localhost`, `127.0.0.1` or `[::1]` |
| `model` | Model name sent to the server (default `default`). The server may ignore it |
| `loginUrl` | The reader's login page, shown when there is no token or the server responds 401 or 403 |
| `tokenEndpoint` | Address that responds `{ "token": "<JWT>" }` based on the session cookie. The token is read for each question, sent as `Authorization: Bearer` and never stored |
| `tokenStorageKey` | `sessionStorage` or `localStorage` key where your login stores the JWT. Any script on the page can read it, so use it only when a cookie is not possible |

### How the reader identifies themselves

**With `url` only (recommended).** The JWT travels in a cookie that your server created as `HttpOnly; Secure; SameSite=Lax`. The browser sends it on its own and no script on the page can read it.

- The site and the server must be under the same domain, such as `docs.example.com` and `ai.example.com`.
- If another address creates the cookie, such as `login.example.com`, it also needs `Domain=example.com`.
- A site on `github.io` needs its own domain for this, or else `tokenStorageKey`.

**With `tokenEndpoint`.** The chat fetches the token with the cookie included, `Accept: application/json`, no cache and a 10-second limit.

- A 401 or 403 response means nobody is logged in.
- Other errors, or a response without `token`, appear as an error in the chat.

**With `tokenStorageKey`.** The token is read first from `sessionStorage` and then from `localStorage`.

### Viewer security rules

- The server configured in a **visited repository** is ignored. There the defaults and the key of the reader apply.
- Embedded HTML pages from a visited repository run isolated from the site, with no access to its storage or to the reader's session.
- HTML pages from the repository the site was built from belong to the site itself and are not isolated. The site reads them at the commit it was built from.
- An invalid configuration is reported in the chat, which never goes back to asking the reader for a key.

```mermaid
sequenceDiagram
  participant N as Browser (chat)
  participant T as tokenEndpoint (optional)
  participant S as Your server
  participant P as AI provider
  N->>T: GET with session cookie
  T-->>N: { "token": "<JWT>" }
  N->>S: POST <url>/chat/completions (cookie or Authorization: Bearer)
  S->>S: verifies the JWT
  S->>P: chat/completions with the server key
  P-->>S: stream
  S-->>N: text/event-stream (data: ... / data: [DONE])
```

### The server contract

**What the server receives.** `POST <url>/chat/completions` with `{ "model", "messages", "stream": true }`, in chat-completions format. The first message, with the `system` role, carries the text of the open page.

**What it responds with.** A `text/event-stream` with the pieces of the response:

```text
data: {"choices":[{"delta":{"content":"Hello"}}]}

data: [DONE]
```

**Status codes.**

- `401` and `403` ask the reader to log in.
- `408`, `425`, `429`, `500`, `502`, `503` and `504` are tried up to 3 times.
- All others show an error.

### Node.js example

The example uses the `jose` library:

```js
import { createServer } from "node:http";
import { Readable } from "node:stream";
import { json } from "node:stream/consumers";
import { pipeline } from "node:stream/promises";
import { jwtVerify } from "jose";

const SITE = "https://docs.example.com";
const MAX_BODY_BYTES = 10_000_000;
const secret = new TextEncoder().encode(process.env.JWT_SECRET);
const tokenRules = { algorithms: ["HS256"], issuer: "https://login.example.com", audience: "docs-ai", requiredClaims: ["sub", "exp"] };

function readToken({ authorization = "", cookie = "" }) {
  return /^Bearer (.+)$/.exec(authorization)?.[1] ?? /(?:^|; )session=([^;]+)/.exec(cookie)?.[1] ?? "";
}

createServer(async (request, response) => {
  const answerWith = (status) => response.writeHead(status).end();
  if (request.headers.origin !== SITE) return answerWith(403);
  response.setHeader("Access-Control-Allow-Origin", SITE);
  response.setHeader("Access-Control-Allow-Credentials", "true");
  response.setHeader("Access-Control-Allow-Headers", "Content-Type, Authorization");
  response.setHeader("Vary", "Origin");
  if (request.method === "OPTIONS") return answerWith(204);
  if (request.method !== "POST" || request.url !== "/v1/chat/completions") return answerWith(404);
  if (request.headers["content-type"] !== "application/json") return answerWith(415);
  if (!(Number(request.headers["content-length"]) <= MAX_BODY_BYTES)) return answerWith(413);

  const session = await jwtVerify(readToken(request.headers), secret, tokenRules).catch(() => null);
  if (!session) return answerWith(401);

  const body = await json(request).catch(() => null);
  if (!Array.isArray(body?.messages)) return answerWith(400);

  const reader = new AbortController();
  response.on("close", () => reader.abort());
  const answer = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: { "Content-Type": "application/json", Authorization: `Bearer ${process.env.OPENAI_API_KEY}` },
    body: JSON.stringify({ model: "gpt-4o-mini", messages: body.messages, stream: true, max_tokens: 1024 }),
    signal: reader.signal,
  }).catch(() => null);
  if (!answer?.ok) return answerWith(answer?.status === 429 ? 429 : 502);

  response.writeHead(200, { "Content-Type": "text/event-stream", "Cache-Control": "no-store" });
  await pipeline(Readable.fromWeb(answer.body), response).catch(() => response.destroy());
}).listen(8080);
```

### Before publishing the server

1. Keep the provider key in an environment variable or a secrets manager, never in the repository or in `config.json`.
2. Verify the JWT signature with a fixed algorithm, as well as the issuer, audience and expiration. Prefer tokens that last minutes.
3. Accept only your site's address in `Origin` and in CORS, never `*`, and only `application/json`.
4. Choose the model and response size on the server, and limit the request size and each person's questions.
5. Do not return the provider's errors and do not log tokens or conversations.
6. Set a spending limit with the provider.

## What no site can erase

Even with automatic erasure, some traces remain out of the site's reach:

- the Network tab of the developer tools;
- the browser history;
- what the provider has already received.

For confidential content, prefer your own server, so that the key never reaches the browser. For generating documentation from the terminal, where the key is also never written to disk, see "Documenting a project with AI".
