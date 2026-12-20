# Servidor MCP e suas ferramentas

O servidor MCP do Git Page Docs (pacote `@gitpagedocs/mcp`) deixa um assistente de IA compatível com o Model Context Protocol trabalhar sobre o seu projeto. O assistente lista, lê, busca e escreve arquivos. Ele também gera documentação com um provedor de IA e consulta recursos de leitura, como a árvore do repositório e a configuração do Git Page Docs.

O servidor expõe **22 ferramentas** e **7 recursos** e se comunica por **stdio**. O cliente MCP (por exemplo, o VS Code) o inicia como processo filho. O servidor não abre porta HTTP e não fica rodando em segundo plano. Para os clientes, ele se identifica com o nome `gitpagedocs-mcp` e com a versão do pacote publicado.

## Como as partes se encaixam

As ferramentas e os recursos do servidor fazem pouco trabalho por conta própria. Sistema de arquivos, configuração e chamadas aos provedores ficam no pacote compartilhado `@gitpagedocs/tools`.

```mermaid
flowchart LR
    Cliente["Cliente MCP<br/>(ex.: VS Code)"] -- "JSON-RPC via stdio" --> Servidor["gitpagedocs-mcp<br/>(@gitpagedocs/mcp)"]
    Servidor --> FS["Ferramentas de arquivos<br/>list_files, read_file, write_file, search_project"]
    Servidor --> IA["Ferramentas de IA<br/>list_ai_*, configure_ai_provider, ask_ai"]
    Servidor --> Docs["Geradores e analisadores<br/>generate_*, analyze_*, validate_docs, update_documentation"]
    Servidor --> Rec["Recuperação<br/>retrieve_context, ask_project"]
    Servidor --> Recursos["Recursos project://"]
    FS & IA & Docs & Rec & Recursos --> Tools["@gitpagedocs/tools"]
    Tools --> Projeto[("Pasta do projeto<br/>(diretório de trabalho)")]
    Tools --> Provedor["Provedor de IA<br/>(chave lida do ambiente)"]
```

A raiz do projeto é sempre o **diretório de trabalho do processo**. O comando MCP não aceita `--root` nem `--cwd`. Para mudar a raiz, configure o diretório de trabalho no cliente.

## Instalar e iniciar

O servidor é iniciado pelo CLI. Para iniciá-lo assim, use Node.js 22.12 ou superior. O pacote do servidor, sozinho, declara Node.js 20 ou superior. `@gitpagedocs/mcp` não tem comando `bin` próprio no npm: o ponto de entrada executável suportado é o CLI publicado.

Instale o CLI no projeto. A instalação inclui o servidor e o runtime TypeScript de que ele precisa:

```bash
npm install --save-dev @gitpagedocs/cli
```

Formas de iniciar:

```bash
# com o CLI instalado globalmente
gitpagedocs mcp start

# execução avulsa, sem instalar
npx --yes @gitpagedocs/cli mcp start

# em um checkout do código-fonte do Git Page Docs
node --import tsx mcp/src/bin.ts
```

No checkout, o ponto de entrada direto é `mcp/src/bin.ts`, e não `index.ts`.

Depois de `mcp start`, o terminal fica esperando mensagens JSON-RPC. Texto digitado na entrada padrão não é tratado como comando de chat. O canal stdout é reservado ao JSON-RPC. Mensagens de falha na inicialização vão para stderr com o prefixo `[gitpagedocs-mcp] failed to start:` (pelo CLI, `Error:`), e o processo termina com código 1.

## Configurar o cliente

No VS Code, crie `.vscode/mcp.json` na raiz do projeto:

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

Para testar a conexão:

1. Abra os controles de servidores MCP do cliente, inicie o GitPageDocs e liste suas ferramentas e recursos.
2. Chame `list_files` com `{"path":".","recursive":false}`.
3. Leia o recurso `project://readme`.

Nenhuma dessas operações precisa de chave de provedor.

O servidor não mostra pedidos de confirmação próprios antes de escrever arquivos ou chamar um provedor. Configure as permissões das ferramentas no cliente MCP.

## Configurar o provedor de IA

### Chaves no ambiente

O servidor lê as credenciais do **ambiente do seu próprio processo**, no momento em que monta cada chamada ao provedor. Ele nunca guarda a chave, nunca a escreve no projeto e nunca a devolve ao cliente. Se um provedor ecoar a chave em uma mensagem de erro, ela é substituída por `[redacted]` antes de chegar ao cliente.

O servidor **não carrega `.env` automaticamente**. Para injetar as variáveis, use o recurso de entradas protegidas ou segredos do cliente MCP. Nunca coloque chaves reais em uma configuração que vai para o repositório. Depois de mudar o ambiente, reinicie o processo MCP.

| Provedor | Variáveis de ambiente |
| --- | --- |
| `openai` | `OPENAI_API_KEY` |
| `anthropic` | `ANTHROPIC_API_KEY` ou `CLAUDE_API_KEY` |
| `gemini` | `GEMINI_API_KEY` ou `GOOGLE_API_KEY` |
| `openrouter` | `OPENROUTER_API_KEY` |
| `ollama` | `OLLAMA_BASE_URL` (opcional) |
| `azure-openai` | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_BASE_URL` |
| `mistral` | `MISTRAL_API_KEY` |
| `deepseek` | `DEEPSEEK_API_KEY` |
| `cohere` | `COHERE_API_KEY` |
| `groq` | `GROQ_API_KEY` |
| `xai` | `XAI_API_KEY` |
| `together` | `TOGETHER_API_KEY` |
| `fireworks` | `FIREWORKS_API_KEY` |
| `perplexity` | `PERPLEXITY_API_KEY` |

O Ollama não exige chave de API. O serviço local e o modelo escolhido precisam estar disponíveis. `OLLAMA_BASE_URL` é opcional.

No Azure OpenAI, `AZURE_OPENAI_BASE_URL` é a URL completa da operação de chat, incluindo o deployment e, quando exigido, o parâmetro de versão da API.

Quando o provedor exige chave e nenhuma está definida, a ferramenta falha com um erro que nomeia as variáveis:

```text
PROVIDER_ERROR: No API key for <provedor>. Set OPENAI_API_KEY in the environment.
```

### Escolha do provedor e do modelo

Há duas formas de escolher o provedor padrão do projeto. A primeira é a ferramenta `configure_ai_provider`. A segunda é o arquivo `.gitpagedocs-mcp.json` na raiz do projeto:

```json
{"provider":"ollama","model":"llama3"}
```

Somente `provider` e `model` são gravados nesse arquivo. As regras de leitura são:

- **Arquivo ausente ou que não é JSON válido:** o provedor padrão é `openai`.
- **JSON legível com provedor desconhecido ou formato errado:** a ferramenta falha com `.gitpagedocs-mcp.json does not name a supported AI provider. Run configure_ai_provider again.`. O servidor não troca para outro provedor por conta própria.

O provedor e o modelo de cada chamada são escolhidos nesta ordem:

| Valor | Ordem de escolha |
| --- | --- |
| Provedor | argumento `provider` da ferramenta → `.gitpagedocs-mcp.json` → `openai` |
| Modelo | argumento `model` da ferramenta → `model` salvo → modelo padrão do provedor no catálogo |

As listas de modelos vêm do catálogo embutido no pacote. Elas não confirmam se o modelo está disponível no serviço naquele momento.

### Tempo limite das chamadas

Uma chamada a provedor que fica **300 segundos** sem a resposta completa termina com erro:

```text
PROVIDER_ERROR: The AI provider did not answer within 300s. Raise GITPAGEDOCS_AI_TIMEOUT_MS for slow local models.
```

Para modelos locais lentos, defina `GITPAGEDOCS_AI_TIMEOUT_MS` no ambiente do servidor. O valor é um número inteiro de milissegundos entre 1 e 3.600.000 (uma hora). Um valor fora desse intervalo ou que não é número inteiro faz o servidor usar o padrão de 300.000.

## Referência das ferramentas

Nas tabelas, `?` marca um argumento opcional. Caminhos e conteúdos são strings relativas à raiz do projeto, e `recursive` é booleano. Os identificadores de provedor precisam vir do catálogo.

Uma chamada bem-sucedida devolve texto. Uma chamada com falha devolve `isError: true` e um texto no formato `CÓDIGO: mensagem`, por exemplo `VALIDATION_ERROR: Path escapes the project root` ou `REPOSITORY_ERROR: File not found`. Argumentos inválidos voltam como `MCP error -32602: …`.

### Arquivos do projeto

Estas ferramentas ficam limitadas à raiz do projeto.

| Ferramenta | Argumentos | Comportamento |
| --- | --- | --- |
| `list_files` | `path?, recursive?` | Lista arquivos e pastas. O padrão é a raiz, sem recursão. Devolve um array JSON, com pastas terminadas em `/` (ex.: `"src/"`). Os internos do repositório não aparecem. |
| `read_file` | `path` | Lê um arquivo de texto UTF-8. |
| `write_file` | `path, content` | Escreve o arquivo inteiro e cria as pastas que faltarem. Responde `Wrote <caminho>`. |
| `search_project` | `query, extension?` | Busca uma substring sem diferenciar maiúsculas de minúsculas. `extension` restringe a busca aos arquivos que terminam com o valor dado (ex.: `".ts"`). Devolve um array JSON de `{file, line, text}`. Uma consulta só com espaços é rejeitada. |

Exemplo de resposta de `search_project` com `{"query":"ANSWER_TWICE","extension":".ts"}`:

```json
[{"file":"src/index.ts","line":2,"text":"export const ANSWER_TWICE = answer * 2;"}]
```

### Catálogo e provedor de IA

| Ferramenta | Argumentos | Comportamento |
| --- | --- | --- |
| `list_ai_providers` | — | Lista os 14 provedores com `id`, `label`, `defaultModel` e `capabilities`. |
| `list_ai_models` | `provider?` | Lista os modelos do catálogo de um provedor, ou de todos quando `provider` é omitido, no formato `{provider, models}`. |
| `configure_ai_provider` | `provider, model?` | Grava `.gitpagedocs-mcp.json` e responde, por exemplo, `Default provider set to gemini (gemini-x).` |
| `ask_ai` | `prompt, provider?, model?, system?` | Envia uma única pergunta, sem histórico de conversa. `system` é uma instrução de sistema opcional. Devolve a resposta do provedor. |

### Recuperação de contexto

| Ferramenta | Argumentos | Comportamento |
| --- | --- | --- |
| `retrieve_context` | `query, maxChars?` | Devolve os trechos dos arquivos de texto mais relevantes para a consulta, com caminho e intervalo de linhas. Não chama provedor. Além do texto, devolve um conteúdo estruturado `{context, sources}`, em que cada fonte tem `path`, `startLine` e `endLine`. Se nenhum termo coincide, devolve o começo dos arquivos; sem texto legível, responde `No matching project text was found.` |
| `ask_project` | `question, provider?, model?` | Recupera os trechos relevantes e os envia ao provedor junto com a pergunta. A resposta termina com uma seção `Sources:` que lista as fontes usadas. |

A recuperação acontece toda em memória:

- **Leitura:** até 1.000 arquivos de texto, cada um com no máximo 128.000 bytes.
- **Trechos:** os arquivos são divididos em trechos de cerca de 1.600 caracteres.
- **Ordenação:** os trechos são classificados pela relevância dos termos em relação à pergunta (BM25).

Nada é indexado em disco e nenhum serviço de embeddings é chamado. O contexto padrão tem 24.000 caracteres. `maxChars` aceita de 200 a 200.000.

### Geradores e analisadores de documentação

Todos aceitam `provider?` para trocar o provedor naquela chamada. Cada um monta um contexto diferente a partir do projeto:

| Ferramenta | Argumentos | Contexto enviado ao provedor |
| --- | --- | --- |
| `generate_documentation` | `path, provider?` | O arquivo indicado, para gerar documentação para desenvolvedores |
| `generate_api_docs` | `path, provider?` | O arquivo indicado, para descrever sua API |
| `generate_database_docs` | `path, provider?` | O arquivo indicado, para descrever seus modelos de dados |
| `analyze_source_code` | `path, provider?` | O arquivo indicado: responsabilidades, problemas e sugestões |
| `generate_readme` | `provider?` | Árvore do repositório e `package.json` |
| `generate_architecture_docs` | `provider?` | Árvore do repositório |
| `analyze_repository` | `provider?` | Árvore do repositório |
| `analyze_project` | `provider?` | Árvore do repositório e `package.json` |
| `generate_changelog` | `provider?` | Até 80 commits (`git log --oneline`). Sem histórico git, usa a árvore do repositório. |
| `generate_release_notes` | `provider?` | O mesmo contexto do changelog |
| `validate_docs` | `provider?` | Os documentos Markdown reunidos do projeto, para revisão |
| `update_documentation` | `path, instructions?, provider?` | O conteúdo atual do arquivo e as instruções. Gera e escreve uma região gerenciada. |

Os geradores `generate_*` e `analyze_*`, `ask_ai` e `validate_docs` **devolvem texto e não salvam nada**. `validate_docs` pede uma revisão ao provedor. Ela não é uma verificação determinística de links.

Só três ferramentas escrevem arquivos: `write_file`, `configure_ai_provider` e `update_documentation`.

`update_documentation` funciona com uma região gerenciada:

- **Delimitação:** a região fica entre `<!-- gitpagedocs:start -->` e `<!-- gitpagedocs:end -->`. Todo o texto fora dela é preservado.
- **Região já existente:** se o arquivo já tem um par válido de marcadores, a ferramenta substitui o conteúdo entre eles.
- **Sem região ou sem arquivo:** se não há par válido, ou se o arquivo ainda não existe, a ferramenta acrescenta uma região nova.

A resposta indica qual dos dois casos ocorreu:

```text
Updated docs/new.md (appended managed region).
```

## Referência dos recursos

Os recursos são somente de leitura e usam o esquema `project://`.

| URI | Tipo | Conteúdo |
| --- | --- | --- |
| `project://structure` | `text/plain` | Árvore recursiva do projeto, iniciada por `Project files:` |
| `project://docs` | `text/markdown` | Documentos Markdown reunidos, cada um com o cabeçalho `### <caminho>` |
| `project://config` | `application/json` | `{sourcePath, config}`: a configuração resolvida do Git Page Docs e o arquivo de onde veio |
| `project://repository` | `text/plain` | Uma linha `package.json:` e o conteúdo do arquivo, vazio quando o arquivo não existe |
| `project://readme` | `text/markdown` | `README.md` |
| `project://ai/providers` | `application/json` | Catálogo de provedores (`id`, `label`, `defaultModel`) |
| `project://ai/models` | `application/json` | Modelos do catálogo por provedor |

Quando um recurso não pode ser lido, a leitura não falha. O conteúdo devolvido começa com `Unavailable: ` seguido do motivo. Isso acontece, por exemplo, com `project://readme` sem `README.md`.

Carregar `project://config` pode importar uma configuração escrita em JavaScript ou TypeScript. As chaves dessa configuração estão descritas em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

## Exemplo de fluxo de trabalho

1. Leia `project://structure` e `project://readme`.
2. Chame `list_ai_providers` e `list_ai_models` e escolha o provedor e o modelo com `configure_ai_provider`.
3. Chame `generate_api_docs` com `{"path":"src/index.ts"}` e revise o rascunho devolvido.
4. Salve o texto aprovado com `write_file`. Para manter uma região gerenciada, use `update_documentation`:

```json
{"path":"docs/api.md","instructions":"Document the public API in English."}
```

O passo de geração envia ao provedor configurado o conteúdo do projeto selecionado para a chamada.

## Limites

**Entradas.** Toda entrada é validada antes de qualquer trabalho começar.

| Entrada | Limite |
| --- | --- |
| `provider` | Precisa estar no catálogo. Valores como `constructor`, `__proto__` ou nomes inexistentes são rejeitados. |
| `model` | Até 200 caracteres, apenas letras, dígitos e `. : / @ _ -` (ex.: `ft:gpt-4o-mini:org/custom_1.0`) |
| `path` | Até 1.024 caracteres |
| `query` | Até 500 caracteres |
| `extension` | Até 32 caracteres |
| `prompt`, `system` e `instructions` | Até 200.000 caracteres |
| `question` (`ask_project`) | De 1 a 4.000 caracteres |
| `content` (`write_file`) | Até 2.000.000 caracteres |
| `maxChars` | Inteiro de 200 a 200.000 |

**Leitura e coleta.**

- **Leitura de arquivo:** até 512.000 bytes.
- **Listagem:** até 2.000 entradas. As árvores reunidas para os geradores e para `project://structure` têm até 400 entradas.
- **Busca:** até 5.000 entradas, 200 resultados e 240 caracteres por linha encontrada.
- **Documentação reunida** (`validate_docs` e `project://docs`): os primeiros 40 arquivos `.md`, `.markdown` ou `.mdx` entre até 2.000 entradas. Arquivos com mais de 40.000 bytes são ignorados.
- **Contexto de arquivo e de Markdown:** limitado a 24.000 caracteres. O excedente é cortado e marcado com `…[truncated]`. Esse não é um limite global do prompt: árvore, `package.json`, um documento existente ou a pergunta do usuário podem somar conteúdo, conforme a ferramenta.
- **Pastas ignoradas na listagem:** pastas de build e de dependências, como `node_modules`, `.git`, `.next`, `out`, `dist`, `prebuilt`, `.turbo` e `coverage`. O `.gitignore` **não** é interpretado, então outros arquivos ignorados pelo git continuam visíveis.

## Proteções do sistema de arquivos

**Caminhos protegidos.** `read_file`, `search_project` e toda ferramenta que lê conteúdo de arquivos recusam estes caminhos:

- `.git/`;
- `.env` e `.env.*`, exceto `.env.example`, `.env.sample` e `.env.template`;
- `.npmrc`, `.netrc` e `.pypirc`;
- chaves SSH privadas: `id_rsa`, `id_dsa`, `id_ecdsa` e `id_ed25519`;
- arquivos de dados com nome de credencial, como `credentials.json`, `secrets.yml` e `service-account.json`;
- arquivos terminados em `.pem`, `.key`, `.p12`, `.pfx`, `.jks` ou `.keystore`.

O conteúdo desses arquivos nunca é devolvido nem enviado a um provedor. Uma busca pelo texto de um segredo dentro de `.env` devolve `[]`.

`write_file` e `update_documentation` recusam os mesmos caminhos e também `.github/workflows/`. Os nomes desses arquivos ainda podem aparecer em uma listagem.

**Contenção na raiz.** As ferramentas conferem tanto o caminho escrito quanto o caminho canônico no disco:

- Caminhos como `../outside.txt` falham com `VALIDATION_ERROR: Path escapes the project root`.
- Leituras e listagens rejeitam links simbólicos e junções que apontam para fora da raiz.
- Antes de criar pastas, as escritas validam o pai existente mais próximo. Elas também rejeitam um link simbólico no destino, mesmo que ele aponte para um arquivo interno.
- `update_documentation` faz essas verificações antes de contatar o provedor, menos as de `.github/workflows/` e de link simbólico no destino, feitas só ao gravar.
- A busca ignora arquivos ligados cujo conteúdo não pode ser lido com segurança.

Essas verificações valem para os links que já existem quando a requisição é tratada. Elas não são um sandbox do sistema operacional contra outro processo que troque caminhos ao mesmo tempo. Rode o servidor apenas em projetos confiáveis, com permissões de arquivo adequadas, e escolha o conteúdo que quer expor.

## Quando algo dá errado

- **Falha de ferramenta:** volta com `isError: true` e uma mensagem prefixada pelo código (`PROVIDER_ERROR`, `VALIDATION_ERROR`, `REPOSITORY_ERROR`...).
- **Recurso indisponível:** volta como `Unavailable: ...`.
- **O servidor não inicia:** consulte o log de stderr do cliente. O stdout é reservado ao JSON-RPC.
- **As ferramentas de arquivos funcionam, mas a geração falha:** verifique a seleção de provedor em `.gitpagedocs-mcp.json`, as credenciais no ambiente do processo (lembre que `.env` não é carregado), a disponibilidade do modelo e a conectividade com o serviço.
- **Um modelo local excede o tempo:** aumente `GITPAGEDOCS_AI_TIMEOUT_MS` e reinicie o processo MCP.

## Validar o servidor em um checkout

Na raiz do repositório do Git Page Docs:

```bash
pnpm run smoke:mcp
pnpm exec vitest run mcp/tests
```

O smoke conecta um cliente MCP real ao servidor e confere as 22 ferramentas e os 7 recursos. Ele roda primeiro na raiz do repositório, sem chaves, e depois em um projeto temporário com um provedor determinístico. Os testes Vitest cobrem a superfície completa, a validação de entradas e a contenção no sistema de arquivos. O fluxo geral de testes do monorepo está em "Desenvolvimento, testes e publicação de versões".
