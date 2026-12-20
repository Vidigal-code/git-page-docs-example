# O arquivo .gitpagedocsconfig, chave por chave

O `.gitpagedocsconfig` guarda as configurações do CLI `gitpagedocs`. São três tipos de informação:

- o que documentar e como, valendo para todos os projetos;
- o que muda em cada projeto;
- como o próprio CLI se comporta (perguntas, cópias de segurança, logs, limites das requisições à IA).

Todas ficam num único arquivo JSON, um por usuário. Ele não fica dentro do projeto.

A chave de API de um provedor de IA **nunca** é gravada nesse arquivo. Ela é pedida a cada execução ou lida de uma variável de ambiente, como explica a página "Documentar um projeto com IA".

## Onde o arquivo fica

O arquivo começa na pasta do CLI, dentro da pasta pessoal do usuário. O caminho é o mesmo em todas as plataformas:

| Sistema | Caminho padrão |
| --- | --- |
| Windows | `C:\Users\<você>\.gitpagedocs\.gitpagedocsconfig` |
| macOS | `/Users/<você>/.gitpagedocs/.gitpagedocsconfig` |
| Linux | `/home/<você>/.gitpagedocs/.gitpagedocsconfig` |

Três mecanismos mudam esse lugar:

- **`gitpagedocs config path <pasta>`** guarda o arquivo em outra pasta a partir de agora. A pasta do CLI passa a guardar um `location.json`, que registra onde o arquivo está, por exemplo `{ "configFile": "/home/ada/Documents/gitpagedocs/.gitpagedocsconfig" }`. Quando o arquivo volta ao lugar padrão, esse `location.json` é apagado.
- **`GITPAGEDOCS_CONFIG_DIR`** é uma variável de ambiente que indica outra pasta do CLI. A troca vale apenas para a execução em que a variável está definida.
- **A primeira execução** (ou `gitpagedocs setup`) pergunta `Folder where .gitpagedocsconfig is saved:`, com a pasta em que ele fica já preenchida como resposta.

O arquivo mantém o nome `.gitpagedocsconfig` em qualquer pasta. A pasta indicada pode ser escrita de três formas:

- `~` é a pasta pessoal. Por exemplo, `~/Documents/gitpagedocs` funciona mesmo dentro de uma resposta no terminal, onde nenhum shell expande o `~`.
- Um caminho relativo começa na pasta em que o comando roda.
- Um caminho que já termina em `.gitpagedocsconfig` aponta diretamente para o arquivo.

Ao mover o arquivo:

- se o destino ainda não tem um `.gitpagedocsconfig`, o arquivo atual é copiado para lá e apagado da origem;
- se o destino já tem um, esse passa a ser o arquivo em uso, e o anterior fica onde estava.

Se o `location.json` estiver danificado, os comandos param com a mensagem:

```text
<pasta do CLI>/location.json does not say where the configuration is. Delete it to use the default place, then run "gitpagedocs config path <folder>" to choose another.
```

```mermaid
flowchart TD
    A[Comando gitpagedocs] --> B{GITPAGEDOCS_CONFIG_DIR definida?}
    B -- sim --> C[Pasta do CLI = valor da variável]
    B -- não --> D["Pasta do CLI = &lt;home&gt;/.gitpagedocs"]
    C --> E{Existe location.json na pasta do CLI?}
    D --> E
    E -- não --> F[Usa a pasta do CLI/.gitpagedocsconfig]
    E -- sim, válido --> G[Usa o caminho de configFile]
    E -- sim, danificado --> H[Erro: apague location.json]
    F --> I{O arquivo existe?}
    G --> I
    I -- não --> J[Valores padrão em memória]
    I -- sim --> K[Leitura e validação de global, projects e config]
```

### Arquivos de versões anteriores

As versões 0.0.38 a 0.0.58 guardavam um `.gitpagedocsconfig` na raiz de cada projeto ou na pasta de configuração do sistema. Esses arquivos não são mais lidos.

Para migrar:

1. Rode `gitpagedocs doctor` para localizar o arquivo antigo de um projeto. O comando também indica a pasta de documentação que o arquivo definia, quando ela é diferente da que está em uso.
2. Defina os mesmos valores com `gitpagedocs config`.
3. Apague o arquivo antigo.

## Estrutura: global, projects e config

O arquivo é um objeto com exatamente três seções:

- **`global`** contém os valores de documentação de que todo projeto parte.
- **`projects`** é uma lista. Cada entrada traz o que um projeto muda e é identificada por `project`, o nome da pasta em que o comando roda. A opção `--project-name` aponta para outra entrada.
- **`config`** define como o CLI se comporta, para todos os projetos.

Exemplo de arquivo completo:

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

### Valores quando o arquivo não existe

Enquanto não há arquivo, o CLI usa estes valores, sem gravar nada:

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

### Regras de leitura e validação

- **Seções e chaves desconhecidas** são recusadas pelo nome. Um erro de digitação nunca passa despercebido.
- **Chaves omitidas em `config`** ficam com o valor padrão. Por exemplo, `{ "config": { "overwrite": true } }` muda só `overwrite`.
- **Seção `global` ausente** equivale aos valores padrão de `global`. Seção `projects` ausente equivale a uma lista vazia.
- **O nome de um projeto** precisa ser o nome de uma pasta: sem barra e diferente de `.`, `..` ou vazio. O motivo é que as cópias de segurança do projeto são guardadas numa pasta com esse nome.
- **Um projeto listado duas vezes** é recusado.

Todos os problemas de um arquivo são informados de uma vez, cada um sob sua chave, para que o arquivo seja corrigido numa única passada:

```text
/home/ada/.gitpagedocs/.gitpagedocsconfig cannot be used:
  - version: this section does not exist: the file has global, projects, config
  - global.languages: "de" is not a language of the site: use pt, en, es
Fix the file, or run "gitpagedocs config clear" to start again.
```

Um arquivo que não é JSON válido também para o comando, com a mesma orientação. `gitpagedocs config clear` funciona mesmo nesse caso. Os comandos que usam as configurações, menos `doctor`, param no arquivo inválido.

### Gravação

O CLI grava sempre as três seções, nesta ordem, com indentação de dois espaços. O arquivo é substituído num único passo: um rascunho temporário é escrito ao lado e depois toma o lugar do original. Assim, uma execução interrompida no meio deixa o arquivo anterior inteiro.

## Como global e o projeto se combinam

A cada execução, o CLI monta as configurações do projeto em três passos:

1. Parte dos valores padrão.
2. Aplica `global` por cima.
3. Aplica a entrada do projeto em `projects` por cima de tudo.

Há uma exceção. `model` e `baseUrl` de `global` pertencem ao provedor com que foram salvos. Se o projeto indica outro provedor, ele não herda nenhum dos dois de `global`, porque a chave seria enviada a outro endereço. Quando um dos lados não indica provedor, os valores são herdados normalmente.

```mermaid
flowchart LR
    D[Padrões] --> G[global]
    G --> P["entrada de projects<br/>(project = nome da pasta<br/>ou --project-name)"]
    P --> R[Configuração em uso]
    G -. "model e baseUrl só se o<br/>provedor for o mesmo" .-> R
```

Exemplo: com `global` igual a `{ "provider": "Ollama (local)", "model": "llama3.2", "baseUrl": "http://localhost:11434" }`, o resultado depende da entrada do projeto:

| Entrada do projeto | Resultado |
| --- | --- |
| nenhuma | provedor `ollama`, `model` `llama3.2`, `baseUrl` `http://localhost:11434` |
| `{ "provider": "ollama", "model": "qwen" }` | provedor `ollama`, `model` `qwen`, `baseUrl` herdado |
| `{ "provider": "Anthropic (Claude)" }` | provedor `anthropic`, sem `model` e sem `baseUrl` |

Valores usados quando nem `global` nem o projeto definem a chave:

| Chave | Valor em uso |
| --- | --- |
| `languages` | `["pt", "en", "es"]` |
| `paths` | `["."]`, ou seja, o projeto inteiro |
| `outputDir` | pasta `gitpagedocs`, salvo outra declarada em `gitpagedocsconfig.json` |
| `contextPrompt` | `Write clear technical documentation for this project.` |
| `layoutsDir` | `gitpagelayouts`, salvo outra declarada em `gitpagedocsconfig.json` |
| `publishPath` | vazio: o site fica na raiz do endereço |

## Chaves de global e de cada projeto

As mesmas chaves valem em `global` e em cada entrada de `projects`. Na linha de comando, elas são escritas como `global.<chave>` ou `project.<chave>`.

| Chave | Tipo | Efeito | Valores aceitos |
| --- | --- | --- | --- |
| `provider` | texto | Provedor de IA que escreve a documentação. | Nome (`Anthropic (Claude)`, `OpenAI`) ou id (`anthropic`), sem diferenciar maiúsculas. Precisa ser um dos 14 provedores conhecidos; `gitpagedocs provider` lista todos. |
| `model` | texto | Modelo do provedor. Sem esta chave, é usado o modelo padrão do provedor. | Texto não vazio. |
| `baseUrl` | texto | Endereço de um provedor hospedado em outro lugar, como Ollama ou Azure. | Começa com `http://` ou `https://`. |
| `languages` | lista | Idiomas das páginas. São escritas no primeiro idioma e traduzidas para os outros. | `pt`, `en`, `es`. `pt` é português do Brasil; `br` e `pt-br` são lidos como `pt`. Os códigos passam para minúsculas e repetições são removidas. |
| `paths` | lista | O que a IA lê: pastas e arquivos do projeto, uma pasta do GitHub (`https://github.com/<owner>/<repo>/tree/<branch>/<folder>`) ou uma página web. | Pelo menos um item, nenhum vazio. |
| `outputDir` | texto | Pasta do site, ou caminho do seu `config.json`. | Texto não vazio. `gitpagedocs/config.json` e `gitpagedocs` indicam a mesma pasta. `gitpagedocs ai` grava a pasta no formato `<pasta>/config.json`. |
| `contextPrompt` | texto | O que é dito à IA sobre o projeto e sobre a documentação desejada. | Qualquer texto. |
| `layoutsDir` | texto | Pasta dos layouts locais. | Texto não vazio. |
| `publishPath` | texto | Pasta do endereço em que o site é publicado: `docs` gera `https://<owner>.github.io/<repo>/docs/`. | Um único nome de pasta, feito de letras, números, `.`, `_` e `-`. São recusados `docs/api`, `.`, `..` e `my docs`. |

## Chaves de config

Na linha de comando, estas chaves são escritas como `config.<caminho>`.

### Comportamento geral

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `interactive` | `true` | Pergunta no terminal o que a linha de comando deixou de fora. Com `false`, só `setup` e `password` perguntam. A opção `-i`/`--interactive` volta a perguntar numa única execução. |
| `autoUpdate` | `true` | Uma vez por dia, no terminal, avisa quando há uma versão mais nova do CLI publicada. |
| `versionControl` | `true` | Mantém as versões anteriores de uma documentação gerada ao lado da nova. |
| `backup` | `true` | Antes de substituir versões da documentação, copia as pastas delas e o `config.json` do site para `<home>/.gitpagedocs/backups/<project>/`. As cinco cópias mais recentes são mantidas. |
| `overwrite` | `false` | Substitui uma documentação existente sem perguntar. Sem terminal, só com `true` uma documentação existente é substituída. A documentação inicial do CLI é trocada sem perguntar em qualquer caso. |

### logging

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `logging.enabled` | `true` | Registra no arquivo de log do dia o que cada comando escreveu, publicou ou alterou, e por que um comando falhou. Nenhuma chave de API é registrada. |
| `logging.level` | `info` | A linha menos importante que entra no log. Valores: `debug`, `info`, `warn`, `error`. Com `debug`, cada requisição ao provedor também é registrada. |
| `logging.outputDir` | `logs` | Pasta dos arquivos de log. Aceita um caminho completo ou uma pasta dentro da pasta do CLI. Os arquivos se chamam `gitpagedocs-<aaaa-mm-dd>.log`. |

Se o log não puder ser escrito, o CLI avisa uma vez e o comando continua.

### documentation

| Chave | Padrão | Efeito |
| --- | --- | --- |
| `documentation.format` | `markdown` | Formato das páginas geradas. `markdown` é o único valor aceito. |
| `documentation.includeExamples` | `true` | Mostra, com exemplos, como usar o que é documentado. |
| `documentation.includeDependencies` | `true` | Documenta as dependências do projeto. |
| `documentation.includeArchitecture` | `true` | Documenta como o projeto é construído, com um diagrama. |
| `documentation.includeApiReference` | `true` | Documenta os comandos, funções e opções que o projeto oferece. |
| `documentation.maxPages` | `12` | Número máximo de páginas da documentação gerada. Número inteiro de 1 a 50. |

### ai

| Chave | Padrão | Efeito | Limites |
| --- | --- | --- | --- |
| `ai.temperature` | `0.3` | Quanto as respostas variam. É enviado apenas aos modelos que aceitam esse parâmetro. | de 0 a 2 |
| `ai.maxRetries` | `3` | Quantas vezes uma requisição que falhou por motivo passageiro é reenviada. | inteiro de 0 a 10 |
| `ai.timeout` | `120000` | Milissegundos que o provedor pode ficar em silêncio antes de a requisição ser abandonada. | inteiro ≥ 1000 |
| `ai.contextChars` | `120000` | Caracteres das fontes enviados ao modelo numa requisição. Reduza para modelos de contexto pequeno. | inteiro ≥ 4000 |
| `ai.concurrency` | `3` | Requisições enviadas ao provedor ao mesmo tempo. Use `1` para um modelo que roda na própria máquina. | inteiro de 1 a 8 |

## Comandos que leem e alteram o arquivo

| Comando | O que faz |
| --- | --- |
| `gitpagedocs config` | No terminal, abre um menu para alterar cada configuração e o lugar do arquivo. Sem terminal, imprime a configuração como `config show`. |
| `gitpagedocs config show [--json]` | Mostra o arquivo e o que uma execução nesta pasta usa. |
| `gitpagedocs config path [pasta]` | Sem argumento, imprime o caminho do arquivo. Com uma pasta, guarda o arquivo nela. |
| `gitpagedocs config keys` | Lista todas as chaves com o seu significado. |
| `gitpagedocs config get <chave>` | Imprime o valor de uma chave, ou `(not set)` quando ela não está definida. |
| `gitpagedocs config set <chave> <valor>` | Grava uma chave. |
| `gitpagedocs config clear` | Apaga o arquivo. |
| `gitpagedocs setup` | Repete as perguntas da primeira execução. |

Os comandos `gitpagedocs config languages` e `gitpagedocs config language [name] <on|off|path|add|remove> [file]` não alteram o `.gitpagedocsconfig`. Eles alteram `site.languages` no `config.json` do site, descrito na página "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

### Exemplos

```bash
gitpagedocs config                                        # cada configuração, passo a passo
gitpagedocs config show                                   # o arquivo e o que uma execução nesta pasta usa
gitpagedocs config path ~/Documents/gitpagedocs           # guarda o arquivo em outra pasta
gitpagedocs config set global.provider "Anthropic (Claude)"
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
gitpagedocs config set project.outputDir docs/config.json
gitpagedocs config set config.overwrite true
gitpagedocs config get project.languages
gitpagedocs config get project.provider --project-name my-api-project
gitpagedocs config clear                                  # apaga o arquivo
```

### Como escrever as chaves e os valores em get e set

**Chaves.** Cada chave tem o prefixo da seção:

- `global.` para os valores de todos os projetos;
- `project.` para a entrada do projeto da pasta atual (ou da indicada com `--project-name`);
- `config.` para o comportamento do CLI, com pontos nos subníveis, como `config.ai.timeout`.

Uma chave desconhecida é recusada com `Unknown setting "<chave>". Run "gitpagedocs config keys" to list them.`

**Valores.** O formato depende do tipo da chave:

| Tipo | Como escrever |
| --- | --- |
| Liga/desliga | `true`, `on`, `yes`, `false`, `off`, `no` |
| Número | o número, como `60000` |
| Lista | itens separados por vírgula: `src, tests ,https://github.com/o/r/tree/main` vira `["src", "tests", "https://github.com/o/r/tree/main"]` |
| Escolha | um dos valores listados para a chave |

**Remover uma chave.** Um valor vazio remove uma chave de `global` ou de um projeto, por exemplo `gitpagedocs config set global.provider ""`. As chaves de `config` sempre têm valor, então um valor vazio é recusado.

**Gravar numa entrada nova.** Gravar uma chave `project.*` cria a entrada do projeto quando ela ainda não existe.

**Valores inválidos.** Um valor que a chave não aceita é recusado antes de qualquer gravação:

```text
config.ai.timeout: expected a number (got "soon").
config.ai.temperature: expected a number from 0 to 2 (got "9").
```

Depois de gravar, `set` mostra a chave, o valor e o caminho do arquivo:

```text
  config.overwrite = true
  Saved to /home/ada/.gitpagedocs/.gitpagedocsconfig
```

### config show

`config show` imprime:

1. o caminho do arquivo, com `(not created yet: the defaults are shown)` quando ele ainda não existe;
2. as seções `global`, `project <nome>` e `config`;
3. um bloco `In use for <projeto>` com os valores efetivos depois da combinação: `provider`, `model`, `languages`, `paths`, `site folder` e `publish path`.

Um projeto sem entrada própria aparece como `(no settings of its own: the ones of global are used)`.

Com `--json`, a saída é um objeto `{ "file": ..., "exists": ..., "config": ... }`.

### O menu de gitpagedocs config

No terminal, a pergunta `What do you want to configure?` oferece estas opções:

- `Defaults of every project` (`global`)
- `This project (<nome>)` (`projects`)
- `How the CLI behaves` (`config`)
- `Where the configuration is saved`
- `Show the configuration`
- `Done`

Cada configuração é perguntada da forma adequada ao seu tipo:

| Tipo de configuração | Forma da pergunta |
| --- | --- |
| Liga/desliga | confirmação |
| Escolha | seleção |
| `provider` | seleção com os provedores conhecidos e `(not set)` |
| `languages` | seleção múltipla de `pt`, `en`, `es` |
| Demais | texto, validado antes de gravar |

Num campo de texto de `global` ou de um projeto, digitar `-` remove a configuração. Cada alteração é gravada na hora.

Se ainda não existe arquivo, o menu começa pelas perguntas da primeira execução.

### Primeira execução e setup

A primeira execução pergunta, nesta ordem:

1. Onde guardar o arquivo: `Folder where .gitpagedocsconfig is saved:`.
2. Se os valores padrão são definidos agora ou depois: `Set the defaults of the AI documentation:` com as opções `Now` ou `Later`.
3. Com `Now`, mais três perguntas, todas gravadas em `global`:
   - o provedor: `AI provider that writes the documentation:`, com a opção `None for now`;
   - os idiomas: `Languages to document (the first is the main one):`;
   - o texto de contexto: `What the AI should know about the documentation you want:`.

`gitpagedocs setup` repete essas perguntas e precisa de um terminal. Sem terminal, use `gitpagedocs config set <key> <value>`.

Como `npm install -g` esconde o que os scripts de instalação imprimem, as perguntas aparecem na primeira vez que `gitpagedocs` é executado. Para respondê-las já durante a instalação, instale com `--foreground-scripts`.

### config clear

`config clear` apaga o arquivo:

- No terminal, pede confirmação (`Remove <caminho>?`). Responder não cancela o comando, que termina com o código 130.
- Com `--yes`, apaga sem perguntar, inclusive um arquivo que não pode ser lido.
- Sem arquivo, avisa `There is no configuration file: nothing to clear.`

Depois de apagar, os valores padrão voltam a valer até a próxima gravação.
