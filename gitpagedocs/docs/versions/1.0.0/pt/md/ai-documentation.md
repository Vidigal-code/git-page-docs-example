# Documentar um projeto com IA

O Git Page Docs pode pedir a um modelo de IA que escreva a documentação de um projeto. O resultado é um site completo, na pasta `gitpagedocs/`, que o visualizador mostra sem nenhum passo extra. O processo tem três etapas:

1. O modelo lê a lista de arquivos e os arquivos principais e **planeja** as páginas.
2. O modelo **escreve** cada página a partir dos arquivos que o plano indicou para ela, no primeiro idioma.
3. O modelo **traduz** cada página para os demais idiomas.

Esta página explica quais provedores e modelos podem ser usados, como a chave de API é obtida e protegida, o que é lido e o que fica de fora, os limites das requisições e como cada etapa funciona.

## Comandos que documentam com IA

```bash
gitpagedocs ai                       # pergunta provedor, modelo, idiomas, o que ler e onde escrever
gitpagedocs document                 # escreve com as configurações salvas
gitpagedocs document folder src/api  # documenta uma pasta em vez dos caminhos salvos
gitpagedocs document --push          # escreve e depois publica
```

- `gitpagedocs ai` faz as perguntas uma a uma, salva as respostas como configurações do projeto em `.gitpagedocsconfig` e depois escreve a documentação. Antes de pedir a chave, oferece publicar, se o repositório for conhecido. Sem terminal, escreve com as configurações como estão.
- `gitpagedocs document` escreve com as configurações salvas e não pergunta nada sobre elas. Ele só publica com `--push`.
- Os escopos substituem os caminhos salvos apenas nessa execução:
  - `document repo` ou `document:repo` documenta o projeto inteiro (`.`);
  - `document file <caminho>` ou `document:file <caminho>` documenta um arquivo;
  - `document folder <caminho>` ou `document:folder <caminho>` documenta uma pasta.

  No terminal, quando o caminho falta, o CLI pergunta `File to document:` ou `Folder to document:`. Sem terminal, o comando para e pede `gitpagedocs document:<file|folder> <path>`.
- O comando `gitpagedocs` sem subcomando também escreve com IA quando a pessoa escolhe um provedor e informa a chave. Com "No AI", ou com a chave vazia e sem a variável de ambiente do provedor, ele escreve o site inicial.

As perguntas de `gitpagedocs ai`, em ordem:

| Pergunta | O que define |
| --- | --- |
| `AI provider:` | O provedor (chave `provider`) |
| `Model:` | O modelo. Só é salvo quando difere do modelo herdado, para que um novo padrão continue valendo |
| `Languages (the first is the main one):` | Os idiomas (`pt`, `en`, `es`). As páginas são escritas no primeiro e traduzidas para os outros |
| `What to document (folders, files or GitHub addresses, separated by commas):` | As fontes (chave `paths`) |
| `Folder of the site (inside the project):` | A pasta do site (chave `outputDir`) |
| `What the AI should know about the documentation you want:` | O pedido ao modelo (chave `contextPrompt`) |

Depois dessas perguntas, o CLI pede a chave de API, que nunca é salva. A seção "A chave de API" explica como.

Antes de enviar qualquer requisição ao modelo, o CLI confirma o que uma documentação existente perderá. Esse comportamento está descrito em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

## Provedores e modelos

O catálogo compartilhado de `@gitpagedocs/tools` reúne 14 provedores. Um provedor pode ser indicado pelo id (`anthropic`) ou pelo nome (`Anthropic (Claude)`, `OpenAI`).

| Id | Provedor | Modelo padrão | Variáveis da chave | Endereço padrão |
| --- | --- | --- | --- | --- |
| `openai` | OpenAI | `gpt-4o-mini` | `OPENAI_API_KEY` | `https://api.openai.com/v1` |
| `anthropic` | Anthropic | `claude-opus-5-5` | `ANTHROPIC_API_KEY`, `CLAUDE_API_KEY` | `https://api.anthropic.com/v1` |
| `gemini` | Google Gemini | `gemini-2.5-flash` | `GEMINI_API_KEY`, `GOOGLE_API_KEY` | `https://generativelanguage.googleapis.com/v1beta/models` |
| `openrouter` | OpenRouter | `openai/gpt-4o-mini` | `OPENROUTER_API_KEY` | `https://openrouter.ai/api/v1` |
| `ollama` | Ollama (local) | `llama3` | nenhuma (não precisa de chave) | `http://localhost:11434` |
| `azure-openai` | Azure OpenAI | `gpt-4o-mini` | `AZURE_OPENAI_API_KEY` | nenhum: defina `baseUrl` |
| `mistral` | Mistral | `mistral-large-latest` | `MISTRAL_API_KEY` | `https://api.mistral.ai/v1` |
| `deepseek` | DeepSeek | `deepseek-chat` | `DEEPSEEK_API_KEY` | `https://api.deepseek.com/v1` |
| `cohere` | Cohere | `command-r-plus` | `COHERE_API_KEY` | `https://api.cohere.com/v2` |
| `groq` | Groq | `llama-3.3-70b-versatile` | `GROQ_API_KEY` | `https://api.groq.com/openai/v1` |
| `xai` | xAI Grok | `grok-2-latest` | `XAI_API_KEY` | `https://api.x.ai/v1` |
| `together` | Together AI | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | `TOGETHER_API_KEY` | `https://api.together.xyz/v1` |
| `fireworks` | Fireworks AI | `accounts/fireworks/models/llama-v3p3-70b-instruct` | `FIREWORKS_API_KEY` | `https://api.fireworks.ai/inference/v1` |
| `perplexity` | Perplexity | `sonar` | `PERPLEXITY_API_KEY` | `https://api.perplexity.ai` |

Dois comandos consultam o catálogo:

```bash
gitpagedocs provider            # lista os provedores com o modelo padrão de cada um
gitpagedocs provider anthropic  # modelo padrão, capacidades, endpoint, chave e modelos
gitpagedocs models              # os modelos de todos os provedores
gitpagedocs models gemini       # os modelos de um provedor; o padrão vem marcado com (default)
```

Os modelos listados são os do catálogo. Qualquer outro nome que o provedor aceite também pode ser usado.

Para um provedor hospedado em outro endereço, como Ollama ou Azure, defina o endpoint em `baseUrl`:

```bash
gitpagedocs config set project.provider ollama
gitpagedocs config set project.baseUrl http://localhost:11434
```

### Como o provedor e o modelo de uma execução são escolhidos

1. **Provedor:** vale o de `--provider` e, na falta dele, o das configurações do projeto. Um projeto sem provedor faz a pergunta `AI provider:` e salva a resposta. Sem terminal, o comando para com a mensagem: `run "gitpagedocs ai" in a terminal, or "gitpagedocs config set project.provider <name>"`.
2. **Modelo:** vale o de `--model`, depois o salvo para esse mesmo provedor e, por último, o modelo padrão do provedor.
3. **Endpoint e modelo salvos:** o `model` e o `baseUrl` salvos só se aplicam ao provedor com que foram salvos. Uma execução que indica outro provedor não os usa. Assim, a chave de um provedor nunca é enviada ao endpoint de outro. Quando a pessoa troca de provedor em `gitpagedocs ai`, o modelo e o endpoint do provedor anterior são removidos.

```bash
gitpagedocs document --provider gemini --model gemini-2.5-pro
```

## A chave de API

A chave serve apenas para a execução corrente e **nunca é gravada**: nem em `.gitpagedocsconfig`, nem nos logs, nem na documentação gerada, nem no que o comando imprime.

### Como ela é obtida

- **Com uma pessoa no terminal:** o CLI pede a chave em um campo mascarado, a cada execução de um comando de IA (`gitpagedocs`, `ai`, `document`, `chat`). A pergunta é `<Provedor> API key:` (no `gitpagedocs`, `GitHub IA API-KEY (optional):`, que aceita uma resposta vazia). Quando a variável de ambiente do provedor está definida, a pergunta termina com `(Enter uses <VARIÁVEL>)`, e Enter usa o valor dela. Uma resposta vazia sem variável definida recebe o aviso `A key is needed. It stays in memory and is never saved.`
- **Sem terminal** (CI, pipe, `--no-interactive`): o CLI lê a chave da primeira variável preenchida do provedor, na ordem da tabela acima. Sem nenhuma, o comando para com a mensagem: `<Provedor> needs a key: set <VARIÁVEL> for this run.`
- **Provedores sem chave**, como o Ollama, não fazem a pergunta.

```bash
# Em CI: a chave vem do ambiente da execução
ANTHROPIC_API_KEY=... gitpagedocs document --no-interactive
```

### Como ela é protegida

- Assim que é obtida, a chave é selada em memória com AES-256-GCM, sob uma chave aleatória de uso único. Ela é decifrada apenas ao montar cada requisição e ao apagá-la do que vai para o log e para a tela.
- O objeto selado aparece como `[redacted]` quando é convertido em texto, serializado em JSON ou inspecionado. Ao final, o material da chave é preenchido com zeros.
- Se o provedor ecoar a chave em uma mensagem de erro, o valor é substituído por `[redacted]` antes de a mensagem ser exibida.
- Todo provedor recebe a chave em um cabeçalho da requisição, nunca na URL. O Google Gemini a recebe em `x-goog-api-key`.
- Com `config.logging.level` igual a `debug`, o log do dia registra cada requisição ao provedor, mas nunca a chave.

## Fontes: o que é lido

A chave `paths` do projeto lista o que o modelo lê. Sem ela, o projeto inteiro é lido. Cada item pode ser:

| Item | Exemplo | Como é lido |
| --- | --- | --- |
| Pasta ou arquivo do projeto | `src`, `README.md` | Do disco, relativo à pasta do projeto |
| Repositório, pasta ou arquivo do GitHub | `https://github.com/<owner>/<repo>/tree/<branch>/<folder>` | Pela API do GitHub, sem clonar |
| Página da web | qualquer outro endereço `http(s)://`, inclusive issues e wikis do GitHub | Baixada uma vez e convertida em texto |

```bash
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
```

Cada arquivo entra uma única vez, na ordem dos caminhos que o citaram. Se nada for encontrado, o comando para com a mensagem `Nothing to document was found in ...`.

### Pastas e arquivos do projeto

- As pastas são percorridas em ordem alfabética, e links simbólicos não são seguidos.
- A pasta da documentação e a pasta de layouts do próprio site nunca são lidas.
- Um arquivo indicado diretamente é lido qualquer que seja a extensão, exceto quando guarda credenciais ou tem mais de 200 000 bytes. Nesses dois casos, o comando para e explica o motivo.

### Repositórios do GitHub

Os endereços aceitos são:

- `https://github.com/<owner>/<repo>` para o repositório inteiro, lido no branch padrão;
- `.../tree/<ref>/<pasta>` para uma pasta;
- `.../blob/<ref>/<arquivo>` para um arquivo.

O nome do branch pode conter barras: até quatro segmentos iniciais são testados como branch.

Uma requisição à API do GitHub lista o repositório. Depois, cada arquivo de que uma página precisa é baixado de `raw.githubusercontent.com`. Nada é clonado e nada é gravado.

Sem token, o GitHub permite 60 listagens por hora. `GITHUB_TOKEN` ou `GH_TOKEN` no ambiente aumenta esse limite e dá acesso a repositórios privados.

Quando o limite é atingido, o comando avisa e sugere `GITHUB_TOKEN`. Quando o repositório é grande demais para uma única listagem, uma nota avisa que só parte dele foi lida. Nesse caso, cite as pastas uma a uma.

### Páginas da web

A página precisa ser texto: conteúdo `text/*`, JSON, XML, JavaScript, YAML ou Markdown. Do HTML fica apenas o texto que uma pessoa lê. Scripts, estilos, `noscript` e `template` são removidos. O resultado é limitado a 200 000 caracteres.

Toda requisição a uma fonte remota se identifica como `gitpagedocs-cli` e é abandonada após 30 segundos sem resposta.

## Fontes: o que fica de fora

Isto vale para o que o CLI encontra ao percorrer uma pasta ou um repositório. Um arquivo indicado diretamente só é recusado por conter credenciais ou, no projeto, por tamanho.

**Pastas ignoradas:** `node_modules`, `.git`, `.next`, `.turbo`, `.cache`, `.venv`, `__pycache__`, `out`, `dist`, `build`, `coverage`, `prebuilt`, `vendor`, `test-results`, `playwright-report`, a pasta da documentação e a pasta de layouts.

**Arquivos de lock:** `pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`, `cargo.lock`, `poetry.lock`, `composer.lock`, `gemfile.lock`, `go.sum`.

**Arquivos gerados:** os terminados em `.min.js`, `.min.css`, `.map` ou `.snap`.

**Arquivos grandes:** os com mais de 200 000 bytes.

**Arquivos com credenciais**, venham de onde vierem, por exemplo `.env`, `.npmrc`, `*.pem`, `credentials.json`, `secrets.yml` e `service-account.json`.

**Arquivos que não são texto.** Só entram arquivos com extensão de texto conhecida (`.md`, `.json`, `.yml`, `.ts`, `.py`, `.go`, `.rs`, `.java`, `.sh`, `.sql` e outras) ou com nomes sem extensão como `Dockerfile`, `Makefile`, `LICENSE`, `README`, `Procfile` e `Justfile`. Um arquivo que contém um byte nulo é descartado, e uma nota final informa isso.

Um arquivo que não pode ser lido também é deixado de fora e citado em uma nota no final da execução.

## Limites das requisições

Os limites ficam em `config.ai` do `.gitpagedocsconfig`:

```json
"ai": { "temperature": 0.3, "maxRetries": 3, "timeout": 120000 }
```

| Chave | Efeito |
| --- | --- |
| `temperature` | Temperatura enviada ao modelo, exceto aos Claude recentes, como `claude-opus-5-5`, que não a aceitam. Se o provedor recusar a temperatura (erro 400 que a menciona), ela deixa de ser enviada pelo resto da execução |
| `timeout` | Milissegundos de silêncio que uma requisição pode ter. Cada trecho recebido reinicia a contagem. Quando o tempo se esgota, a requisição é interrompida e pode ser reenviada |
| `maxRetries` | Quantas vezes uma requisição que falhou por motivo passageiro é reenviada |
| `contextChars` | Caracteres de fontes que uma requisição leva |
| `concurrency` | Quantas páginas são escritas ou traduzidas ao mesmo tempo |

```bash
gitpagedocs config set config.ai.maxRetries 5
```

### Quando uma requisição é reenviada

Uma requisição é reenviada nestes casos:

- falha de conexão;
- status 408, 409, 425, 429 ou 500 em diante;
- erro que o próprio provedor marca como passageiro.

A espera começa em 1 segundo e dobra a cada falha, até 30 segundos. Ela nunca é menor que o tempo que o provedor pediu.

Uma requisição não é reenviada quando:

- o provedor pede uma espera maior que 120 segundos;
- a pessoa interrompeu a requisição;
- parte da resposta já foi exibida na tela;
- o provedor avisa que repetir não adianta (`x-should-retry: false`).

Uma falha de conexão com um provedor sem chave, como o Ollama, aparece em uma linha que sugere verificar se o programa está rodando.

### Quanto de fonte cada requisição leva

- **Planejamento:** a lista de arquivos ocupa até 40% de `contextChars`. O conteúdo dos arquivos principais ocupa o restante.
- **Por arquivo:** um único arquivo ocupa no máximo um terço de `contextChars`. Um arquivo mais longo é cortado: apenas o começo é enviado, seguido de uma linha avisando que o arquivo continua.
- **Espaço mínimo:** quando o espaço restante fica abaixo de 500 caracteres, nenhum outro arquivo entra.
- **Leitura:** os arquivos são lidos seis de cada vez, e cada um é lido uma única vez, mesmo que várias páginas precisem dele.
- **Lista de arquivos longa:** quando a lista não cabe no espaço, ela é resumida. As pastas mais profundas passam a aparecer com a contagem de arquivos, depois as mais rasas, até a lista caber.

## Como o plano, as páginas e as traduções são gerados

```mermaid
flowchart TD
    A[paths do projeto] --> B[Coleta das fontes<br/>local, GitHub, web]
    B --> C[Lista de arquivos<br/>+ arquivos principais]
    C --> D[Plano: JSON com as páginas]
    D -->|resposta inválida| D2[Um novo pedido do plano]
    D2 --> E
    D --> E[Escrita de cada página<br/>a partir dos arquivos dela]
    E -->|resposta cortada| E2[Um pedido de continuação]
    E2 --> F
    E --> F[Tradução de cada página<br/>para os outros idiomas]
    F --> G[gitpagedocs/docs/versions/&lt;versão&gt;/]
```

### O plano

O modelo recebe a lista de arquivos, com o tamanho de cada um, e o conteúdo de até 12 arquivos principais. Os arquivos principais são, em ordem de prioridade, os mais próximos da raiz entre:

- `README`;
- os manifestos `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `composer.json`, `pom.xml`, `build.gradle` e `Gemfile`;
- `ARCHITECTURE` e `CONTRIBUTING`.

O modelo também recebe o `contextPrompt` e as opções de `config.documentation`:

| Chave | Efeito no plano e nas páginas |
| --- | --- |
| `maxPages` | Número máximo de páginas. A primeira é sempre uma visão geral |
| `includeArchitecture` | Uma página de arquitetura e diagramas Mermaid onde as partes se encaixam |
| `includeApiReference` | Páginas de referência: comandos, opções, funções, endpoints ou chaves |
| `includeDependencies` | O que o projeto exige para ser instalado e executado |
| `includeExamples` | Exemplos de uso tirados das fontes; com `false`, as páginas não têm exemplos |

O modelo responde com um único objeto JSON:

```json
{"pages":[{"slug":"overview","title":"...","description":"...","sources":["README.md","src/"]}]}
```

- **`sources`:** lista os caminhos exatos de que a página será escrita. Uma pasta terminada em `/` vale por todos os arquivos dela.
- **`slug`:** vira o nome do arquivo. O CLI o converte para minúsculas sem acentos, com hífens, e acrescenta `-2`, `-3`… quando o nome se repete. Sem slug, o nome é `page-<n>`.
- **Páginas excedentes:** as que passam de `maxPages` são descartadas.
- **Resposta inválida:** se a resposta não for um plano válido, o modelo recebe o motivo e responde mais uma vez. Se falhar de novo, o comando para e sugere repetir a execução ou escolher outro modelo com `gitpagedocs config`.

### As páginas

Cada página é escrita no primeiro idioma, a partir dos arquivos de suas `sources`. Quando nenhum deles existe, são usados os arquivos principais. Ao mesmo tempo, rodam até `concurrency` páginas.

O modelo responde com o título, a descrição e o Markdown da página, entre marcadores. Uma resposta que para antes do fim é continuada uma vez. Se ainda assim ficar cortada, uma nota pede que você leia a página e complete o que falta. Uma resposta vazia conta como falha.

Uma página que o modelo se recusa a escrever é deixada de fora, citada em uma nota, e as demais continuam. Se nenhuma página puder ser escrita, o comando falha.

### As traduções

Cada página é traduzida para cada idioma além do primeiro (`pt` é português do Brasil; `br` e `pt-br` são equivalentes). O tradutor mantém sem alteração os blocos de código, o código inline, os comandos, os nomes de arquivo, os endereços, os identificadores e os nomes de produto. Dentro do código, traduz só os comentários, os marcadores e o texto dos diagramas. Ele não acrescenta nem remove nada.

Uma página que não pôde ser traduzida permanece no idioma principal nesse idioma, e uma nota avisa.

### Quando o provedor para de responder

Quando uma requisição falha de vez, por um motivo que não é recusa, o CLI deixa de enviar requisições. Ele reúne o que foi escrito até ali e o que falta: as páginas não escritas e quantas páginas não foram traduzidas para cada idioma.

- **No terminal:** a execução mostra o que falta e pergunta `Write the documentation without it?`. A resposta padrão é não, o que cancela.
- **Sem terminal:** nada é escrito, e o comando para listando o que falta. Assim, uma documentação incompleta não substitui uma completa.

### O resultado

As páginas são gravadas em `gitpagedocs/docs/versions/<versão>/<idioma>/md/<página>.md`, junto com a configuração da versão. `<versão>` é a versão do `package.json` do projeto ou, na falta dela, `1.0.0`.

No final, o CLI informa quantas páginas foram escritas e em quais idiomas, e mostra as notas acumuladas como `Note: ...`. A organização da pasta e o que uma nova escrita preserva estão em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

## Conversar com o mesmo modelo: `gitpagedocs chat`

O `chat` usa o mesmo provedor, o mesmo modelo, a mesma chave selada e os mesmos limites de `config.ai`, menos `contextChars` e `concurrency`:

```bash
gitpagedocs chat "what does this project do?"
git diff | gitpagedocs chat "review this diff"
gitpagedocs chat --project "where is the API key read?"
```

Sem pergunta e em um terminal, o comando abre uma conversa. Os comandos da conversa são `/clear`, `/help` e `/exit`, e Ctrl+C interrompe uma resposta. Com `--project`, cada pergunta segue com os trechos mais próximos dos arquivos de texto da pasta atual, os mesmos que `document` lê, e as fontes usadas são impressas. `--system` substitui as instruções iniciais dadas ao modelo.
