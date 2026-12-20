# Linha de comando: comandos, opções e perguntas

O pacote `@gitpagedocs/cli` instala o comando `gitpagedocs`. Esse comando faz quatro coisas:

- escreve o site de documentação de um projeto;
- documenta o projeto com IA;
- publica o site com GitHub Pages;
- inicia o servidor MCP.

Esta página descreve, para cada comando, o que ele faz, quais opções aceita, o que pergunta no terminal e o que faz quando ninguém pode responder.

```bash
npm install -g @gitpagedocs/cli   # instala o comando `gitpagedocs`
gitpagedocs                       # escreve o site do projeto atual, perguntando o que falta

# ou sem instalar:
npx @gitpagedocs/cli
```

O CLI exige Node.js 22.12 ou mais recente. As perguntas e as mensagens aparecem em inglês, e esta página as reproduz como o terminal as mostra.

## Visão geral dos comandos

| Comando | O que faz |
| --- | --- |
| `gitpagedocs` | Escreve o site na pasta atual. No terminal, pergunta os layouts, o repositório, o provedor de IA e onde publicar |
| `gitpagedocs --home [--search true\|false]` | Gera o próprio site como arquivos estáticos em `gitpagedocshome/`. Só funciona num checkout do repositório do Git Page Docs |
| `gitpagedocs ai` | Configura a documentação com IA pergunta por pergunta, escreve a documentação e oferece publicá-la |
| `gitpagedocs document [scope] [path]` | Escreve a documentação com IA a partir das configurações salvas. O `scope` pode ser `repo`, `file` ou `folder` |
| `gitpagedocs document:repo` · `document:file [path]` · `document:folder [path]` | Fazem o mesmo, cada um com um escopo fixo |
| `gitpagedocs chat [question...]` | Conversa com um modelo (`--system`, `--project`) |
| `gitpagedocs deploy` · `pages` · `pages deploy` | Publicam com GitHub Pages a documentação que já existe |
| `gitpagedocs pages actions` | Configura o GitHub Pages do repositório para ser construído pelo GitHub Actions, e nada mais |
| `gitpagedocs config` | Abre um menu que altera cada configuração passo a passo |
| `gitpagedocs config show [--json]` · `path [folder]` · `keys` · `get <key>` · `set <key> <value>` · `languages` · `language <words...>` · `clear` | Leem, movem, alteram ou removem a configuração e os idiomas do site |
| `gitpagedocs password` | Faz o site pedir uma senha antes de mostrar a documentação |
| `gitpagedocs setup` | Repete as perguntas da primeira execução |
| `gitpagedocs provider [id]` · `models [provider]` | Listam os provedores de IA e seus modelos |
| `gitpagedocs info [topic] [--json]` | Explicam o que o CLI faz e como este projeto está configurado |
| `gitpagedocs doctor` | Verifica o que o CLI precisa na máquina e no projeto |
| `gitpagedocs docs` | Reescreve as regiões gerenciadas de README, CONTRIBUTING e SECURITY |
| `gitpagedocs mcp` · `mcp start` | Iniciam o servidor MCP do projeto via stdio |
| `gitpagedocs version` · `-v` · `--version` | Mostram a versão |
| `gitpagedocs update` | Informa se há uma versão mais nova publicada e como instalá-la |
| `gitpagedocs help [command]` · `-h` · `--help` | Mostram os comandos e as opções, de todos ou de um comando |

`gitpagedocs info commands` imprime a mesma lista com os argumentos de cada comando.

## Opções globais

As opções globais podem vir antes ou depois do comando. As duas linhas abaixo são equivalentes:

```bash
gitpagedocs --provider anthropic document
gitpagedocs document --provider anthropic
```

| Opção | Efeito |
| --- | --- |
| `--owner <owner>` | Dono (owner) no GitHub do repositório de onde o site é publicado |
| `--repo <repo>` | Repositório no GitHub de onde o site é publicado |
| `--path <folder>` | Pasta do endereço sob a qual a documentação é publicada, por exemplo `docs` |
| `--push` | Faz commit e push da documentação e configura o GitHub Pages |
| `--output <folder>` | Pasta da documentação dentro do projeto (padrão: `gitpagedocs`) |
| `--layoutconfig` | Gera os layouts no projeto em vez de usar os oficiais |
| `--layouts-dir <folder>` | Pasta dos layouts locais (padrão: `gitpagelayouts`) |
| `--provider <name>` | Provedor de IA desta execução, por nome ou id |
| `--model <name>` | Modelo desta execução |
| `--project-name <name>` | Entrada da configuração a usar (padrão: o nome da pasta) |
| `--home` | Gera o próprio site como arquivos estáticos (num checkout do repositório do Git Page Docs) |
| `--search <true\|false>` | Só vale com `--home`. Define se a página inicial é a busca de repositórios (`true`) ou a documentação (`false`) |
| `-i, --interactive` | Pergunta o que a linha de comando não informa, mesmo que a configuração desligue as perguntas |
| `--no-interactive` | Nunca pergunta. Usa as opções, a configuração e os padrões |
| `-y, --yes` | Igual a `--no-interactive` |
| `-v, --version` | Mostra a versão |
| `-h, --help` | Mostra os comandos e as opções |

Algumas regras se aplicam a esses valores:

- **`--provider`** aceita o id (`anthropic`) ou o nome (`Anthropic (Claude)`). Um nome desconhecido interrompe o comando com `--provider "<nome>" is not a provider the CLI knows: run "gitpagedocs provider" to list them.`
- **`--owner` e `--repo`** só aceitam nomes que o GitHub aceita: letras, números, `.`, `_` e `-`.
- **`--project-name`** precisa ser um nome válido. Sem a opção, o nome vem da pasta atual. Se a pasta não tiver nome utilizável, o CLI pede `--project-name <name>`.
- **`--search`** sem `--home` termina com `--search belongs to --home.`

As pastas do site são escolhidas nesta ordem de prioridade:

1. `--output` e `--layouts-dir`;
2. `outputDir` e `layoutsDir` da configuração do projeto;
3. as pastas que o próprio projeto declara em `gitpagedocsconfig.json`;
4. as pastas padrão `gitpagedocs/` e `gitpagelayouts/`.

### Opções e comandos que não existem mais

Versões anteriores aceitavam alguns nomes que hoje são recusados com mensagem explícita e código de saída `1`:

| Digitado | Recusa |
| --- | --- |
| `--build`, `--serve`, `--full`, `--ai`, `--pages-actions`, `--user` | `unknown option '<opção>'` |
| `init`, `providers` | `Unknown command "<palavra>".` |

Qualquer outra palavra solta também é recusada, por exemplo `Unknown command "x". Run "gitpagedocs help" to see the commands and options.` Um comando que recebe argumentos demais também falha, como `doctor everything` (`too many arguments for 'doctor'`). O mesmo vale para um argumento obrigatório ausente, como `config get` (`missing required argument 'key'`).

## Quando o CLI pergunta

Antes de fazer qualquer pergunta, o CLI verifica se alguém pode respondê-la:

- **Terminal:** só há terminal quando a entrada e a saída padrão são ambas um terminal (TTY), e nenhuma das variáveis `CI` ou `GITHUB_ACTIONS` vale `true`.
- **Ordem de decisão:** havendo terminal, `--interactive` liga as perguntas. Senão, `--no-interactive` ou `--yes` as desligam. Sem nenhuma dessas opções, vale `config.interactive` do `.gitpagedocsconfig`.

```mermaid
flowchart TD
  A[Comando iniciado] --> B{stdin e stdout são TTY<br/>e CI/GITHUB_ACTIONS ≠ true?}
  B -- não --> N[Nada é perguntado]
  B -- sim --> C{--interactive / -i?}
  C -- sim --> S[Pergunta o que falta]
  C -- não --> D{--no-interactive ou --yes / -y?}
  D -- sim --> N
  D -- não --> E{config.interactive}
  E -- true --> S
  E -- false --> N
```

As perguntas aparecem no formato da biblioteca de prompts: texto, seleção, seleção múltipla, confirmação e campo mascarado. Em perguntas de texto, apertar Enter aceita o valor sugerido. Abandonar uma pergunta, por exemplo com Ctrl+C, encerra o comando com `Cancelled.` e o código `130`.

Os comandos que conversam com a pessoa são `gitpagedocs`, `ai`, `document` e `config`. Quando podem perguntar, eles mostram primeiro o banner:

```text
  Git Page Docs
  by Vidigal-code
  https://github.com/Vidigal-code/git-page-docs
```

Se ainda não existe configuração, esses comandos fazem as perguntas da primeira execução antes de continuar. As mesmas perguntas são descritas em `gitpagedocs setup`, mais abaixo.

## `gitpagedocs`: escrever o site

Sem comando, `gitpagedocs` escreve o site da pasta atual. No terminal, faz as perguntas abaixo, nesta ordem:

| Pergunta | Tipo | Quando é feita / o que vale |
| --- | --- | --- |
| `Layout source` | seleção | Não é feita com `--layoutconfig`. Opções: `Official layouts (remote)` (nada é escrito no repositório), `Local layouts` (gerados em `<layoutsFolder>/`) e, se o site já lê layouts de um endereço próprio, `The layouts the site has now`. Começa no que o site já usa, ou em `Local layouts` se houver `--layouts-dir` |
| `Layouts folder (inside the project):` | texto | Só se `Local layouts` foi escolhido sem `--layouts-dir` |
| `GitHub owner (optional):` | texto | Não é feita com `--owner`. Sugere o owner do `origin` do clone |
| `GitHub repo (optional):` | texto | Não é feita com `--repo`. Sugere o repositório do `origin` |
| `GitHub IA (optional):` | seleção | `No AI` (o site inicial; a documentação que já existe é mantida) ou um dos provedores. Começa em `--provider`, no provedor salvo ou em `No AI` |
| `GitHub IA API-KEY (optional):` | mascarada | Chave do provedor escolhido. Se ficar vazia num provedor que exige chave, o CLI escreve o site inicial |
| `GitHub Publish Path (optional):` | texto | Só se o repositório é conhecido e não há `--path`. Sugere o caminho da última execução. `/` significa a raiz |
| nota `Site address` | — | Mostra o endereço que o site terá |
| `GitHub Publish (optional):` | confirmação | Não é feita com `--push`. Padrão: não |

Com `--push`, o owner e o repositório são obrigatórios. Nesse caso, uma resposta vazia é recusada com `A name is needed.`

O provedor escolhido e o caminho de publicação ficam salvos na entrada do projeto. A próxima execução os sugere primeiro.

Depois das perguntas, o CLI escreve o site:

- **Com provedor e chave:** o modelo escreve a documentação do projeto.
- **Sem provedor ou sem chave:** o CLI escreve o site inicial (`config.json`, `langs/`, `docs/`, `icon.svg`).
- **Com publicação escolhida:** o site é publicado em seguida.

O que acontece com um site que já existe está em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas".

```bash
gitpagedocs --layoutconfig
gitpagedocs --output docs --layouts-dir layouts
gitpagedocs --push --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
```

### `--home` e `--search`

`gitpagedocs --home` gera o próprio visualizador como site estático. O comando só funciona onde existe `frontend/package.json`, ou seja, num checkout de `https://github.com/Vidigal-code/git-page-docs`.

Regras das opções que acompanham `--home`:

- **`--output`** escolhe a pasta de destino. O padrão é `gitpagedocshome`, e `--output .` é recusado.
- **`--path`** define o caminho base, formado por nomes de pasta com letras, números, `.`, `_` e `-`.
- **`--search true`** faz a página inicial ser a busca de repositórios.

Se a pasta de destino contém arquivos que não vêm de um home anterior, o CLI pergunta `<pasta>/ already holds files that are not an earlier home. Replace everything in it?`, com padrão não. A pergunta não é feita quando `config.overwrite` está ligado. Sem terminal, o comando para e sugere outra pasta ou `gitpagedocs config set config.overwrite true`.

A distribuição gerada está detalhada em "Publicação com GitHub Pages".

```bash
gitpagedocs --home --search true
```

## Documentação com IA

### `gitpagedocs ai`

`gitpagedocs ai` configura a documentação com IA e, em seguida, a escreve. As respostas ficam salvas como configurações do projeto. As perguntas são:

| Pergunta | O que guarda |
| --- | --- |
| `AI provider:` | `provider` |
| `Model:` | `model`, salvo só se for diferente do modelo que o projeto herdaria |
| `Languages (the first is the main one):` | `languages` (`pt`, `en`, `es`) |
| `What to document (folders, files or GitHub addresses, separated by commas):` | `paths`. É preciso pelo menos um item |
| `Folder of the site (inside the project):` | `outputDir` |
| `What the AI should know about the documentation you want:` | `contextPrompt` |

Depois, se o repositório é conhecido pelas opções ou pelo `origin`, o comando oferece publicar com `GitHub Publish Path (optional):` e `GitHub Publish (optional):`. Por fim, pede a chave do provedor num campo mascarado.

Sem terminal, `ai` não pergunta nada. Escreve com as configurações como estão e só publica com `--push`.

### `gitpagedocs document`

`gitpagedocs document` escreve a documentação com as configurações salvas e não oferece publicar. Para publicar, use `--push`. Um escopo substitui o `paths` salvo apenas nesta execução:

| Forma | O que é lido |
| --- | --- |
| `document` | O `paths` das configurações |
| `document repo` · `document:repo` | O projeto inteiro (`.`) |
| `document file <path>` · `document:file <path>` | Um arquivo |
| `document folder <path>` · `document:folder <path>` | Uma pasta |

Sem o caminho, o terminal pergunta `File to document:` ou `Folder to document:`. Sem terminal, o comando para com `Name the file to document: gitpagedocs document:file <path>.`

Um escopo desconhecido é recusado com `Unknown scope "<x>": use repo, file, folder.`

```bash
gitpagedocs document                 # escreve com as configurações salvas
gitpagedocs document folder src/api  # documenta uma pasta em vez dos paths salvos
gitpagedocs document --push          # escreve e depois publica
```

### Provedor, modelo e chave

O provedor de uma execução é o de `--provider` ou, na falta dele, o salvo para o projeto. Se nenhum dos dois existe:

- **Com terminal:** o CLI pergunta `AI provider:` e salva a resposta.
- **Sem terminal:** o comando para com `No AI provider is set for <projeto>: run "gitpagedocs ai" in a terminal, or "gitpagedocs config set project.provider <name>".`

O modelo é o de `--model` ou o salvo para aquele mesmo provedor. Um modelo ou endpoint salvo para outro provedor não é usado.

A chave do provedor é pedida a cada execução, num campo mascarado. Sem terminal, ela é lida da variável de ambiente do provedor, e `gitpagedocs provider <id>` mostra o nome dessa variável. Se a variável não existe, o comando para.

Quando o provedor para de responder antes de a documentação ficar completa:

- **Com terminal:** o CLI lista o que falta e pergunta `Write the documentation without it?`, com padrão não.
- **Sem terminal:** nada é escrito e o comando termina com erro, listando o que falta.

Os detalhes estão em "Documentar um projeto com IA".

### `gitpagedocs chat`

`gitpagedocs chat` conversa com um modelo. Com uma pergunta, ou com texto enviado por pipe, o comando imprime a resposta e termina. Sem pergunta, no terminal, abre uma conversa.

| Opção | Efeito |
| --- | --- |
| `--system <instructions>` | O que o modelo recebe antes da conversa, no lugar das instruções habituais |
| `--project` | Responde a partir dos arquivos de texto da pasta atual. Os trechos mais relevantes vão junto com cada pergunta, e as fontes são impressas (`Sources: ...`) |

```bash
gitpagedocs chat                                  # conversa: /clear · /help · /exit (ou Ctrl+C duas vezes)
gitpagedocs chat "what does this project do?"     # uma resposta, depois o comando termina
git diff | gitpagedocs chat "review this diff"    # o texto do pipe é anexado à pergunta
gitpagedocs chat --provider gemini --model gemini-2.5-pro --system "Answer in Portuguese" "..."
gitpagedocs chat --project "where is the API key read?"
```

Dentro de uma conversa, cada linha digitada é uma mensagem:

| Entrada | Efeito |
| --- | --- |
| `/clear` | Esquece a conversa |
| `/help` | Mostra a ajuda |
| `/exit` · `/quit` | Sai |
| Ctrl+C durante uma resposta | Interrompe a resposta sem sair da conversa |
| Ctrl+C duas vezes | Sai (`Press Ctrl+C again to exit.`) |

A resposta vai para a saída padrão. O prompt `› `, os avisos e a linha final com o provedor e o tempo (`<rótulo> · 1.2s`) vão para a saída de erro. Assim, a resposta pode ser redirecionada sem ruído.

Uma resposta que falha durante a conversa não encerra a conversa. Sem terminal e sem pergunta, o comando para com `Give the question: gitpagedocs chat "your question", or pipe it in.`

## Publicação

### `gitpagedocs deploy`, `pages` e `pages deploy`

Os três comandos são equivalentes: publicam a documentação que existe. `pages` sozinho executa `pages deploy`.

O comando segue estes passos:

1. Se a pasta da documentação está num formato que o site não consegue mostrar, o comando para e pede que o site seja escrito de novo com `gitpagedocs`.
2. Pergunta `GitHub owner:` e `GitHub repository:`, com o `origin` como sugestão. Ambos são obrigatórios. Sem terminal, os nomes vêm de `--owner`/`--repo` ou do `origin` do clone.
3. Sem `--path`, pergunta `Folder of the site to publish under ("/" is its root):`, sugerindo o `publishPath` salvo.
4. Confirma `Publish <pasta>/ to <endereço>?`, com padrão sim.
5. Se ainda não há site, escreve primeiro o site inicial.
6. Se a pasta não é um repositório git, pergunta `This folder is not a git repository. Create one here (git init)?`. Sem terminal, para e pede `git init`.

```bash
gitpagedocs deploy
gitpagedocs pages deploy --owner vidigal-code --repo energy-bill-ai-parser --path git-docs
```

Antes de escrever qualquer coisa, a publicação verifica três condições e para, explicando o que fazer, se alguma falhar:

- a pasta não pode estar dentro de outro repositório git;
- o clone precisa estar num branch;
- o `origin` precisa ser o repositório indicado.

Essas verificações, o workflow `gitpagedocs-pages.yml` e o endereço final estão em "Publicação com GitHub Pages".

### `gitpagedocs pages actions`

`gitpagedocs pages actions` apenas configura o GitHub Pages do repositório para ser construído pelo GitHub Actions, através do GitHub CLI (`gh`). O repositório é obtido como em `deploy`, e o comando confirma com `Set GitHub Pages of <owner>/<repo> to be built by GitHub Actions?`.

Se o `gh` não está instalado, ou se o GitHub recusa a mudança, o comando termina com erro e indica onde escolher "GitHub Actions" nas configurações de Pages do repositório.

## Configuração, senha e primeira execução

### `gitpagedocs config`

No terminal, `gitpagedocs config` abre o menu `What do you want to configure?`:

| Opção do menu | Seção |
| --- | --- |
| `Defaults of every project` | `global` |
| `This project (<projeto>)` | entrada do projeto em `projects` |
| `How the CLI behaves` | `config` |
| `Where the configuration is saved` | pergunta `Folder where .gitpagedocsconfig is saved:` |
| `Show the configuration` | igual a `config show` |
| `Done` | sai |

Dentro de uma seção, cada chave aparece com o valor atual e é editada pelo tipo de pergunta mais adequado:

- **Interruptores:** confirmação.
- **Escolhas fixas:** seleção.
- **`provider`:** seleção entre os provedores ou `(not set)`.
- **`languages`:** seleção múltipla.
- **Demais chaves:** texto. Em `global` e no projeto, `-` ou uma resposta vazia removem a chave.

Sem terminal, `config` imprime o mesmo que `config show`.

### Subcomandos de `config`

| Subcomando | Efeito |
| --- | --- |
| `config show [--json]` | Mostra o arquivo (`global`, o projeto, `config`) e o que uma execução nesta pasta usa: provider, model, languages, paths, site folder, publish path. Com `--json`, imprime `{ "file", "exists", "config" }` |
| `config path [folder]` | Mostra onde está o `.gitpagedocsconfig`. Com uma pasta, passa a guardá-lo ali |
| `config keys` | Lista cada chave com o que ela guarda |
| `config get <key>` | Mostra uma chave. Um valor ausente aparece como `(not set)` |
| `config set <key> <value>` | Altera uma chave. Um valor vazio (`""`) remove uma chave de `global` ou do projeto |
| `config languages` | Lista os idiomas registrados em `site.languages` do `config.json` do site |
| `config language [name] <on\|off\|path\|add\|remove> [file]` | Altera um idioma do site |
| `config clear` | Remove o arquivo de configuração. No terminal, confirma com `Remove <caminho>?` (padrão não) |

```bash
gitpagedocs config show
gitpagedocs config path ~/Documents/gitpagedocs
gitpagedocs config set global.provider "Anthropic (Claude)"
gitpagedocs config set project.paths src,https://github.com/owner/repo/tree/main/docs
gitpagedocs config set config.overwrite true
gitpagedocs config get project.languages
gitpagedocs config clear
```

As chaves e seus valores estão em "O arquivo .gitpagedocsconfig, chave por chave".

Em `config language`, o nome e a ação podem vir em qualquer ordem (`pt off` ou `off pt`). Sem o nome, o terminal pergunta:

- para `add`: `Name of the language to add (for example de, pt-BR, Deutsch):`;
- para as outras ações, uma seleção: `Language to turn on:`, `Language to turn off:`, `Language to point to another file:` ou `Language to remove:`.

Sem terminal, o nome é obrigatório. A ação `path` exige o arquivo. A ação `add` cria o arquivo do novo idioma a partir do arquivo do idioma padrão.

Os dois comandos de idioma precisam de um site já escrito. Se ele não existe, param com `<pasta>/config.json was not found: run "gitpagedocs" to write the site, then manage its languages.`

```bash
gitpagedocs config languages
gitpagedocs config language pt off
gitpagedocs config language add de
gitpagedocs config language es path gitpagedocs/langs/es.json
```

### `gitpagedocs password`

`gitpagedocs password` faz o site pedir uma senha antes de mostrar a documentação. O comando exige um terminal e um site já escrito.

1. Pergunta `Documentation password:`, com no mínimo 4 caracteres.
2. Pergunta `Confirm the password:`. Se as duas senhas forem diferentes, nada é alterado.
3. Grava `site.docsAccess` com `enabled: true` e a chave pública.
4. Imprime uma única vez a chave privada, que também abre a documentação.

O funcionamento no site está em "O visualizador do site: busca, navegação, idiomas e senha".

### `gitpagedocs setup`

`gitpagedocs setup` repete as perguntas da primeira execução e exige um terminal. Sem terminal, recomenda `gitpagedocs config set <key> <value>`. As perguntas são:

1. Nota `First run`: as respostas podem ser mudadas depois com `gitpagedocs config`, e a chave de um provedor nunca é salva.
2. `Folder where .gitpagedocsconfig is saved:`
3. `Set the defaults of the AI documentation:`, com as opções `Now` e `Later`.
4. Com `Now`:
   - `AI provider that writes the documentation:` (`None for now` ou um provedor);
   - `Languages to document (the first is the main one):`;
   - `What the AI should know about the documentation you want:`.

O comando aceita a opção oculta `--first-run`, que só pergunta quando ainda não há configuração. Um `npm install -g` não consegue fazer essas perguntas, porque o npm esconde a saída dos scripts de instalação. Para respondê-las logo na instalação, use `--foreground-scripts`, ou simplesmente execute `gitpagedocs`.

## Consulta e manutenção

| Comando | Saída |
| --- | --- |
| `provider` | Lista os provedores com id, nome e modelo padrão |
| `provider <id>` | Mostra modelo padrão, capacidades, endpoint, como a chave é obtida (`asked at each run, or read from <VAR>; never saved`, ou `not needed`) e modelos |
| `models [provider]` | Lista os modelos de um provedor ou de todos, marcando o padrão com `(default)`. Qualquer outro nome que o provedor aceite também pode ser configurado |
| `info [topic] [--json]` | Tópicos: `project`, `structure`, `content`, `languages`, `commands`, `settings`, `ai`. Um tópico desconhecido termina com erro e lista os válidos |
| `doctor` | Verifica `node`, `git`, `gh (optional)`, `configuration`, `project folders`, `site` e, quando existe, `earlier settings` |
| `docs` | Reescreve as regiões gerenciadas de `README.md`, `CONTRIBUTING.md` e `SECURITY.md`. O texto fora dos marcadores fica intacto, e um arquivo ausente é criado |
| `mcp` · `mcp start` | Escreve na saída de erro `[gitpagedocs] Starting the MCP server over stdio (Ctrl+C stops it).` e reserva a saída padrão ao protocolo |
| `version` | Imprime `gitpagedocs <versão> (node <versão do Node>)` |
| `update` | Mostra `Installed` e `Latest`, e os comandos `npm i -g @gitpagedocs/cli@<versão>` ou `npm i -D @gitpagedocs/cli@<versão>` |

`doctor` marca cada verificação com um destes símbolos:

| Marca | Significado |
| --- | --- |
| `[ok]` | Está certo |
| `[x]` | Precisa ser corrigido |
| `[--]` | Ausente, mas ainda não é necessário |
| `[!]` | Aviso |

A falta do `git` conta como falha. A falta do `gh` não conta. Se alguma verificação falhar, o comando termina com `<n> checks need attention.` e código `1`.

`update` consulta o registro de `npm_config_registry`, ou `https://registry.npmjs.org`, com limite de 6 segundos. Se não há resposta, `Latest` aparece como `unknown`.

### Aviso de nova versão

Quando um comando termina bem num terminal e `config.autoUpdate` está ligado, o CLI consulta o registro, no máximo uma vez a cada 24 horas e com limite de 2 segundos. A data da última consulta fica em `update-check.json`, na pasta do CLI. Se há uma versão mais nova, a saída de erro mostra:

```text
  gitpagedocs <nova> was published (this is <atual>): run "gitpagedocs update" to see how to install it.
```

O comando `update` não dispara esse aviso.

## Sem terminal

Em CI, num pipe, com `--no-interactive` ou `--yes`, ou com `config.interactive: false`, nada é perguntado:

- **`gitpagedocs`** escreve o site inicial, com os layouts oficiais ou os que o site já tem. O `origin` do clone não é lido. Para escrever o site para um repositório, informe `--owner` e `--repo`.
- **`gitpagedocs --push`, `deploy`, `pages` e `pages actions`** obtêm o repositório de `--owner`/`--repo` ou do `origin` do clone. O caminho vem de `--path` ou do `publishPath` salvo.
- **Comandos de IA** leem a chave da variável de ambiente do provedor e param se ela não existir. Sem provedor configurado, também param.
- **`ai`** usa as configurações como estão. **`document:file` e `document:folder`** exigem o caminho.
- **Substituir uma documentação existente** interrompe o comando, explicando o motivo, a menos que `config.overwrite` seja `true`.
- **Uma geração que o provedor não deixa terminar** não escreve nada e lista o que falta.
- **`config`** imprime a configuração. **`config clear`** remove o arquivo sem confirmar. **`config language`** exige o nome.
- **`password` e `setup`** recusam-se a rodar, porque precisam de um terminal.
- **`chat`** exige uma pergunta, na linha de comando ou via pipe.

O indicador de progresso também se adapta: sem terminal, cada etapa vira uma linha `<etapa>...` na saída de erro.

## Saídas e códigos de saída

Os resultados vão para a saída padrão. Avisos, progresso e erros vão para a saída de erro.

Um erro que a pessoa pode corrigir aparece numa única linha iniciada por `Error:`. Isso inclui erro na linha de comando, erro na configuração, falta de conexão e arquivo que o sistema recusa escrever. Recusas do analisador de opções vêm seguidas de `(Run "gitpagedocs help" to see the commands and options.)`. Um erro inesperado é mostrado com o stack, para que possa ser reportado.

Nenhuma mensagem leva uma chave de API: o valor de qualquer chave da execução é removido do texto. Ao fim de cada comando, com sucesso ou não, as chaves da execução são apagadas da memória. Uma falha é anotada no log do dia, exceto em dois casos: quando a pessoa cancelou e quando o analisador recusou a linha de comando.

| Código | Quando |
| --- | --- |
| `0` | O comando fez o que foi pedido. Inclui `--help` e `--version` |
| `1` | O comando não conseguiu: opção ou comando recusado, erro de uso, falha de verificação do `doctor`, erro inesperado |
| `130` | A pessoa cancelou uma pergunta ou uma confirmação (`Cancelled.`) |

```bash
gitpagedocs --no-interactive --owner vidigal-code --repo energy-bill-ai-parser
echo $?   # 0 quando o site foi escrito
```
