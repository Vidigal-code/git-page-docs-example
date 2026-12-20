# Chat de IA no site e console /ai

O visualizador do Git Page Docs permite que o leitor converse com um modelo de IA sem sair da documentação. Há duas superfícies para isso:

- **A gaveta de chat**: um painel lateral aberto pelo botão de chat da barra lateral da documentação. O texto da página aberta segue como contexto da conversa.
- **O console `/ai`**: uma página própria do site, por exemplo `https://vidigal-code.github.io/git-page-docs/ai`. Nela se escolhe o provedor, o modelo e a chave, testa-se a conexão e envia-se mensagens.

A chave do provedor pode ficar em dois lugares:

1. **No navegador do leitor**, guardada num cofre cifrado com uma **senha local**. A chave nunca é gravada em claro e só é decifrada no momento de cada requisição.
2. **Num servidor seu**, configurado em `site.aiChatServer`. Nesse caso nenhuma chave chega ao navegador e o leitor é reconhecido pelo login do seu site, com um JWT.

```mermaid
flowchart LR
  Leitor[Leitor] --> Gaveta[Gaveta de chat]
  Leitor --> Console["Console /ai"]
  Gaveta --> Escolha{site.aiChatServer?}
  Console -- sem aiChatServer --> Cofre
  Escolha -- não --> Cofre["Cofre cifrado<br/>(senha local)"]
  Cofre -- chave decifrada por requisição --> Provedor[Provedor de IA]
  Escolha -- sim --> Servidor["Seu servidor<br/>(JWT)"]
  Servidor -- chave do servidor --> Provedor
```

## Configuração: as chaves `site.aiChat*`

O chat é configurado no objeto `site` de `gitpagedocs/config.json`. A estrutura completa desse arquivo está em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `aiChatEnabled` | `true` (qualquer valor diferente de `false`) | Mostra o botão de chat na barra lateral e monta a gaveta |
| `aiChatAutoLockSeconds` | `10` | Segundos sem atividade antes de o chat ser apagado, ou trancado quando `aiChatEraseOnLock` é `false`. `0` desliga o bloqueio |
| `aiChatEraseOnLock` | `true` (qualquer valor diferente de `false`) | O fim do tempo ocioso apaga todas as conversas, os anexos, as chaves, a senha e o provedor escolhido. O cofre fica só na memória da página, então recarregar a página também o apaga |
| `aiChatServer` | não definido | Servidor seu que responde ao chat. Nenhuma chave de provedor chega ao navegador |

Exemplo com um minuto de tolerância e o cofre preservado na aba:

```json
{ "site": { "aiChatEnabled": true, "aiChatAutoLockSeconds": 60, "aiChatEraseOnLock": false } }
```

O valor de `aiChatAutoLockSeconds` é tratado como entrada não confiável:

- um texto numérico como `"60"` é convertido em número;
- um valor que não é número finito, ou que é negativo, volta ao padrão `10`;
- valores fracionários são arredondados.

## Provedores e modelos da gaveta

O seletor da gaveta oferece quatro provedores. Cada um usa o catálogo compartilhado de `@gitpagedocs/tools`, descrito em "O pacote compartilhado @gitpagedocs/tools":

| Provedor na gaveta | Id no catálogo | Modelo padrão |
| --- | --- | --- |
| OpenAI | `openai` | `gpt-4o-mini` |
| Anthropic Claude | `anthropic` | `claude-opus-5-5` |
| Google Gemini | `gemini` | `gemini-2.5-flash` |
| Ollama | `ollama` | `llama3` |

O seletor lista todos os modelos do catálogo de cada provedor, com o modelo padrão primeiro. Cada opção aparece no formato `Provedor · Modelo`, por exemplo `OpenAI · GPT-4o mini`, `Anthropic Claude · Sonnet 4.6`, `Google Gemini · 2.5 Flash` ou `Ollama · Llama 3`.

- **Nome do provedor**: vem das chaves de `langmenu` `aiChatProviderOpenAI`, `aiChatProviderClaude`, `aiChatProviderGemini` e `aiChatProviderOllama`. Valores antigos que traziam o modelo entre parênteses, como `OpenAI (GPT-4o-mini)`, são exibidos sem esse sufixo.
- **Nome do modelo**: vem do catálogo.
- **Modelo retirado do catálogo**: um modelo salvo que o catálogo não lista mais é trocado pelo padrão do provedor. No envio, os nomes de modelo do Ollama não são reescritos, porque ele serve o que o usuário baixou localmente.
- **Disponibilidade**: o catálogo não verifica se o provedor ainda oferece o modelo.
- **Ollama**: não precisa de chave e usa por padrão o endereço `http://localhost:11434`.
- **Aparência do seletor**: é a mesma lista suspensa dos seletores de idioma e de tema, pintada pelo tema ativo.

**Anexos.** A mensagem pode levar arquivos, enviados ao provedor em base64:

- arquivos `audio/*` viram anexos de áudio; os demais viram imagens;
- apenas o Gemini recebe áudio;
- quando outra IA responde a uma conversa que tinha áudio, os anexos de áudio são retirados do histórico enviado a ela.

## O cofre cifrado e a senha local

Sem `site.aiChatServer`, a gaveta e o console `/ai` guardam as chaves num cofre protegido por uma senha que só o leitor conhece. Ele funciona assim:

1. **Criação**: a primeira senha digitada cria o cofre. A partir daí, só essa senha o abre.
2. **Derivação da chave**: a senha deriva uma chave AES-256-GCM por PBKDF2-HMAC-SHA-256, com 210.000 iterações e um sal aleatório de 16 bytes. Cada cifragem usa também um IV aleatório de 12 bytes.
3. **Verificação da senha**: o cofre cifra um valor fixo de verificação. Uma senha errada é detectada antes de qualquer chave ser decifrada.
4. **Conteúdo cifrado**: cada chave de provedor é cifrada separadamente. As conversas também são cifradas, na entrada `gitpagedocs:conversations` do mesmo cofre. Se o armazenamento do navegador não tiver espaço, as conversas são gravadas sem os anexos.
5. **Uso da chave**: a chave é decifrada só no momento do envio de cada pergunta e nunca fica no estado da página.

Os **nomes** dos provedores salvos ficam em claro. Os valores das chaves, não.

**Onde o cofre fica.** Depende de `aiChatEraseOnLock`:

| `aiChatEraseOnLock` | Onde fica o cofre | Quando some |
| --- | --- | --- |
| `true` (padrão) | Na memória da página | Ao fim do tempo ocioso, ao recarregar ou ao fechar a página |
| `false` | No `sessionStorage` da aba, na chave `gitpagedocs:vault` | Quando a aba ou o navegador é fechado |

Versões anteriores gravavam o cofre em `localStorage`. Esse registro antigo só é removido com `aiChatEraseOnLock: false`, quando o chat é aberto.

**Esqueceu a senha?** O botão **Reset password**, abaixo do botão da senha, apaga o cofre inteiro: chaves, conversas e verificador da senha. Depois disso, o leitor cria uma senha nova. No console `/ai`, o mesmo papel cabe ao link *Forgot password? Reset (erases saved keys)*.

```mermaid
stateDiagram-v2
  [*] --> loading
  loading --> create: sem cofre
  loading --> locked: cofre existe
  create --> unlocked: primeira senha cria o cofre
  locked --> unlocked: senha correta
  unlocked --> locked: cadeado, ou tempo ocioso com aiChatEraseOnLock false
  unlocked --> create: tempo ocioso com aiChatEraseOnLock true
  locked --> create: Reset password
```

## Bloqueio por inatividade

**O que conta como atividade.** Qualquer evento de ponteiro, tecla, roda do mouse ou toque dentro da gaveta.

**Contagem regressiva.** Perto do fim do prazo, um **modal centralizado** mostra uma contagem no idioma escolhido:

- normalmente ela aparece dez segundos antes do limite;
- se o limite for menor que vinte segundos, ela ocupa a segunda metade do prazo.

O modal tem dois botões. Um mantém a sessão. O outro encerra a sessão na hora, o que também acontece quando a contagem chega a zero. Enquanto o modal está aberto, outras interações não renovam o prazo: só o botão de manter a sessão o faz.

**Quando o relógio corre.**

- Com `aiChatEraseOnLock: true`, o relógio corre enquanto houver algo a apagar: uma conversa, ou uma chave salva ou apenas digitada com o chat desbloqueado. Isso vale também com a gaveta fechada. Uma senha sozinha não liga o relógio, para dar tempo ao leitor de buscar a chave.
- Com `aiChatEraseOnLock: false`, o relógio só corre com a gaveta aberta e desbloqueada.
- Em ambos os casos, o relógio para enquanto uma resposta está chegando.
- Depois que o computador hiberna, o primeiro movimento já encerra a sessão se o prazo tiver passado.

**O que acontece no fim do prazo.**

- **`aiChatEraseOnLock: true`**: apaga tudo o que o chat guarda e avisa o leitor.
- **`aiChatEraseOnLock: false`**: só descarta a senha da memória. As chaves e as conversas continuam cifradas no `sessionStorage` da aba, e a tela de senha volta a aparecer.

**O cadeado.** Ele tranca sem apagar, qualquer que seja o valor de `aiChatEraseOnLock`. As chaves e as conversas são cifradas com a senha, que a página esquece, e voltam quando a senha é digitada de novo. Um chat trancado não é apagado pelo tempo ocioso.

**O console `/ai`.** Segue a mesma regra. Ele mostra *The conversation and the key will be erased in Ns.* com o botão **Keep using**. Com `aiChatEraseOnLock: false`, o console não tranca.

**Acessibilidade do modal.**

- Prende o foco: Tab e Shift+Tab circulam pelos botões, e Escape cancela.
- Esconde tudo o que está atrás dele.
- Segue o tema ativo, claro ou escuro, e se adapta até larguras de celular.

**Textos do modal.** Vêm de `langmenu`:

- `aiChatAutoLockTitle`;
- `aiChatAutoLockDesc`, com o marcador `{seconds}`;
- `aiChatAutoLockConfirmBtn`;
- `aiChatAutoLockCancelBtn`;
- as chaves `aiChatAutoErase*`, usadas quando o tempo ocioso apaga.

## Conversas, histórico e uma IA por conversa

**Abas e rascunhos.** Cada conversa tem uma aba e um rascunho próprios. Uma conversa continua recebendo sua resposta enquanto outra está sendo lida. Fechar uma aba vazia a descarta. Fechar uma aba com mensagens a envia para o histórico.

**Histórico.**

- Lista as conversas agrupadas pelo dia da última mensagem: hoje, ontem ou a data completa no idioma da página.
- É dividido em páginas e tem uma busca, que encontra as conversas em que todas as palavras digitadas aparecem. Os resultados vêm da mais recente para a mais antiga.
- Permite abrir ou apagar cada conversa.
- O título de cada conversa é o começo da primeira pergunta, com até 60 caracteres.
- Dura a sessão: fica na memória da página, ou cifrado na aba quando `aiChatEraseOnLock` é `false`.

**Uma IA por conversa.**

- As configurações aplicam o provedor e o modelo a todas as conversas ou só à conversa atual.
- A **engrenagem** de cada aba e de cada item do histórico troca a IA daquela conversa a qualquer momento, ou devolve a ela a IA de todas.
- A IA que responde recebe a conversa inteira, inclusive o que outra IA disse.
- A caixa de mensagem mostra qual IA vai responder.

**Outros comportamentos.**

- **Respostas higienizadas**: antes de serem exibidas, as respostas perdem scripts, formulários, frames e imagens.
- **Largura da gaveta**: 400 px por padrão, entre 300 e 800 px. Ajuste arrastando a borda esquerda ou com as setas do teclado na alça, 24 px por toque.
- **Aba de ajuda**: o botão com ponto de exclamação no cabeçalho abre a aba **"How to use and risks"**, que pode ser lida antes de existir senha. Ela explica o cofre e a decifragem por requisição, traz um passo a passo, os eventos do fluxo e os riscos que permanecem. Seu texto vem das chaves `langmenu` `aiChatInfo*`, com um item de lista por linha; `{seconds}` mostra o valor de `aiChatAutoLockSeconds`.
- **Cores dos botões**: botões na cor primária usam o token derivado `--primary-foreground`, e controles nativos seguem `--color-scheme`. Os dois são calculados a partir da paleta do layout.

## Erros e novas tentativas

Esta seção vale para a gaveta. O console `/ai` tenta uma só vez e mostra o erro em inglês.

**Falhas transitórias.** Os códigos HTTP `408`, `425`, `429`, `500`, `502`, `503` e `504` levam a até 3 tentativas no total, com espera de 600 ms e depois 1,2 s. Só uma tentativa que falhou por inteiro é repetida: se parte da resposta já chegou ao leitor, não há nova tentativa, para não duplicar o texto.

**Mensagens de erro.** O erro final aparece na própria resposta como uma frase comum, nunca como um código entre colchetes. A frase vem de `langmenu`:

| Situação | Chave |
| --- | --- |
| Falha de rede ou CORS | `aiChatErrorNetwork`; com `aiChatServer`, `aiChatServerErrorNetwork` |
| 401 ou 403, ou cofre trancado sem chave para o provedor | `aiChatError401`; com `aiChatServer`, `aiChatServerError401` |
| 429 | `aiChatError429` |
| 500 ou mais | `aiChatError500` |
| Outros erros | `aiChatErrorGeneric` |

Toda mensagem de erro termina com `aiChatRetryHint`, que por padrão é *Try again!*.

**Resposta interrompida.** Se a resposta parar de chegar no meio, a requisição é cancelada e o aviso de rede é acrescentado ao texto.

## O console `/ai`

O console é uma página simples, na paleta padrão do visualizador, para configurar o acesso e conversar direto com o provedor.

**Desbloqueio.** Na primeira visita, o console pede *Create a local password to encrypt your API keys.*. Nas seguintes, com `aiChatEraseOnLock: false`, pede *Enter your local password to unlock.*.

**Depois de desbloqueado**, o console mostra:

- **Provider**: seleção do provedor.
- **Model**: campo de texto livre.
- **API key (stored encrypted)**: campo mascarado para a chave.
- **Save key**: grava a chave cifrada no cofre.
- **Test connection**: testa a conexão com o provedor.
- Uma área de mensagens com o botão **Send**.

**Com servidor próprio.** Quando o site tem `site.aiChatServer`, o console não pede chave e mostra apenas: *This site answers through its own server: no API key is needed. Use the assistant inside the documentation.*

## Um servidor próprio com JWT

Com `site.aiChatServer`, o chat conversa com o seu servidor em vez do provedor de IA:

- a chave do provedor fica no servidor;
- ninguém precisa informar uma chave;
- o leitor é reconhecido pelo login do seu site.

```json
{ "site": { "aiChatServer": { "url": "https://ai.example.com/v1", "loginUrl": "https://login.example.com" } } }
```

| Chave | Efeito |
| --- | --- |
| `url` | Endereço base do servidor. O chat envia para `<url>/chat/completions`. Precisa ser `https`, ou `http` em `localhost`, `127.0.0.1` ou `[::1]` |
| `model` | Nome do modelo enviado ao servidor (padrão `default`). O servidor pode ignorá-lo |
| `loginUrl` | Página de login do leitor, exibida quando falta o token ou o servidor responde 401 ou 403 |
| `tokenEndpoint` | Endereço que responde `{ "token": "<JWT>" }` a partir do cookie de sessão. O token é lido a cada pergunta, enviado como `Authorization: Bearer` e nunca guardado |
| `tokenStorageKey` | Chave de `sessionStorage` ou `localStorage` onde o seu login guarda o JWT. Qualquer script da página consegue lê-la, então use apenas quando um cookie não for possível |

### Como o leitor se identifica

**Só com `url` (recomendado).** O JWT viaja num cookie que o seu servidor criou como `HttpOnly; Secure; SameSite=Lax`. O navegador o envia sozinho e nenhum script da página consegue lê-lo.

- O site e o servidor precisam estar sob o mesmo domínio, como `docs.example.com` e `ai.example.com`.
- Se outro endereço cria o cookie, como `login.example.com`, ele precisa também de `Domain=example.com`.
- Um site em `github.io` precisa de um domínio próprio para isso, ou então de `tokenStorageKey`.

**Com `tokenEndpoint`.** O chat busca o token com o cookie incluído, `Accept: application/json`, sem cache e com limite de 10 segundos.

- Uma resposta 401 ou 403 significa que ninguém está logado.
- Outros erros, ou uma resposta sem `token`, aparecem como erro no chat.

**Com `tokenStorageKey`.** O token é lido primeiro de `sessionStorage` e depois de `localStorage`.

### Regras de segurança do visualizador

- O servidor configurado num **repositório visitado** é ignorado. Ali valem os padrões e a chave do leitor.
- As páginas HTML embutidas de um repositório visitado rodam isoladas do site, sem acesso ao seu armazenamento nem à sessão do leitor.
- As páginas HTML do repositório a partir do qual o site foi construído são do próprio site e não são isoladas. O site as lê no commit em que foi construído.
- Uma configuração inválida é informada no chat, que nunca volta a pedir uma chave ao leitor.

```mermaid
sequenceDiagram
  participant N as Navegador (chat)
  participant T as tokenEndpoint (opcional)
  participant S as Seu servidor
  participant P as Provedor de IA
  N->>T: GET com cookie de sessão
  T-->>N: { "token": "<JWT>" }
  N->>S: POST <url>/chat/completions (cookie ou Authorization: Bearer)
  S->>S: verifica o JWT
  S->>P: chat/completions com a chave do servidor
  P-->>S: stream
  S-->>N: text/event-stream (data: ... / data: [DONE])
```

### O contrato do servidor

**O que o servidor recebe.** `POST <url>/chat/completions` com `{ "model", "messages", "stream": true }`, no formato chat-completions. A primeira mensagem, com papel `system`, leva o texto da página aberta.

**O que ele responde.** Um `text/event-stream` com os pedaços da resposta:

```text
data: {"choices":[{"delta":{"content":"Hello"}}]}

data: [DONE]
```

**Códigos de status.**

- `401` e `403` pedem que o leitor faça login.
- `408`, `425`, `429`, `500`, `502`, `503` e `504` são tentados até 3 vezes.
- Os demais mostram um erro.

### Exemplo em Node.js

O exemplo usa a biblioteca `jose`:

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

### Antes de publicar o servidor

1. Guarde a chave do provedor numa variável de ambiente ou num gerenciador de segredos, nunca no repositório nem em `config.json`.
2. Verifique a assinatura do JWT com um algoritmo fixo, além do emissor, da audiência e da expiração. Prefira tokens que durem minutos.
3. Aceite só o endereço do seu site em `Origin` e no CORS, nunca `*`, e só `application/json`.
4. Escolha o modelo e o tamanho da resposta no servidor, e limite o tamanho da requisição e as perguntas de cada pessoa.
5. Não devolva os erros do provedor e não registre tokens nem conversas.
6. Defina um limite de gastos no provedor.

## O que nenhum site consegue apagar

Mesmo com o apagamento automático, alguns rastros ficam fora do alcance do site:

- a aba Rede das ferramentas do desenvolvedor;
- o histórico do navegador;
- o que o provedor já recebeu.

Para conteúdo confidencial, prefira o servidor próprio, de modo que a chave nunca chegue ao navegador. Para a geração de documentação pelo terminal, onde a chave também nunca é gravada em disco, veja "Documentar um projeto com IA".
