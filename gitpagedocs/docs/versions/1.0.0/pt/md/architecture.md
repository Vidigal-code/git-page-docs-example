# Arquitetura do monorepo

O Git Page Docs é um único repositório (`git-page-docs`) com quatro pacotes que trabalham juntos:

- o **CLI**, que escreve os dados do site;
- o **visualizador**, que mostra esses dados;
- o **servidor MCP**, que oferece os mesmos serviços a clientes de IA;
- o **núcleo compartilhado**, onde fica a lógica de negócio usada pelos outros três.

Esta página serve a quem vai trabalhar no código. Ela mostra onde cada parte mora, quem depende de quem e por onde passam os dados, do comando `gitpagedocs` até a página aberta no navegador.

## Visão geral das pastas

O repositório é um monorepo **pnpm + turborepo**:

```text
git-page-docs/
|-- frontend/     # Visualizador Next.js 15 (exportação estática)
|-- cli/          # O CLI interativo, publicado com o bin `gitpagedocs`
|-- mcp/          # Servidor Model Context Protocol (@gitpagedocs/mcp)
|-- tools/        # @gitpagedocs/tools — o ÚNICO lugar da lógica de negócio compartilhada
|-- gitpagedocs/  # Contrato do usuário: configuração + documentação versionada (mantido estável)
|-- gitpagelayouts/ # Casa canônica dos layouts: JSON + documentação por layout gerada (layouts:sync)
|-- e2e/          # Especificações Playwright de ponta a ponta
`-- tsconfig.base.json · turbo.json · pnpm-workspace.yaml · vitest.config.ts
```

| Área | Pacote | Responsabilidade |
| --- | --- | --- |
| `frontend/` | `@gitpagedocs/frontend` (privado) | Visualizador Next.js App Router. Mostra a documentação versionada e multilíngue, os 254 temas, a gaveta de chat de IA e o console `/ai`. É compilado a partir da raiz do repositório. |
| `cli/` | `@gitpagedocs/cli`, bin `gitpagedocs` | CLI interativo (`commander` + `@clack/prompts`). Escreve o site em `gitpagedocs/`, documenta um projeto com IA, publica com GitHub Pages e inicia o servidor MCP. |
| `mcp/` | `@gitpagedocs/mcp` | Servidor MCP (SDK 1.32) com 22 ferramentas e 7 recursos. Todas as ferramentas delegam a `tools/`. |
| `tools/` | `@gitpagedocs/tools` | Núcleo compartilhado: sistema de IA com 14 provedores, segredos só de sessão, cofre cifrado do navegador, redação de segredos, caches, carregador de configuração, serviços de sistema de arquivos e de documentação. |
| `gitpagedocs/` | — | O contrato voltado ao usuário: `config.{json,js,ts,xml,txt,ini}` e `docs/versions/**`. Nenhuma refatoração pode quebrá-lo. |

A divisão de trabalho segue uma regra simples:

- o frontend é dono do carregamento e da apresentação da documentação;
- o CLI é dono da criação dos arquivos e dos fluxos de comando;
- o MCP expõe os serviços compartilhados pelo seu protocolo;
- tudo o que mais de uma dessas superfícies usa fica em `tools/`.

## O workspace pnpm

O arquivo `pnpm-workspace.yaml` declara a raiz e os quatro pacotes:

```yaml
packages:
  - "."
  - "frontend"
  - "cli"
  - "tools"
  - "mcp"
```

A raiz também é um pacote. O `package.json` dela tem as seguintes características:

- chama-se `gitpagedocs-monorepo` e é privado (`"private": true`);
- fixa o gerenciador com `"packageManager": "pnpm@10.33.2"`;
- exige `"node": ">=22.12.0"`;
- repete a lista de pacotes em `workspaces`;
- concentra os scripts de build, teste e publicação.

Cada pacote declara a sua própria versão mínima de Node.js:

| Onde | Node.js exigido |
| --- | --- |
| Raiz do monorepo e CLI publicado | 22.12 ou mais novo |
| `frontend/` | `>=20.9.0` |
| `mcp/` e `tools/` | 20 ou mais novo |

A raiz e o `frontend/` se referem aos pacotes pelo protocolo `workspace:*`:

```json
{ "dependencies": { "@gitpagedocs/tools": "workspace:*" } }
```

O bloco acima é do `frontend/package.json`. A raiz declara `@gitpagedocs/tools` e `@gitpagedocs/mcp` da mesma forma nas suas `devDependencies`.

Na raiz, `pnpm.overrides` fixa versões de dependências transitivas:

```json
{ "overrides": { "next>postcss": "8.5.23", "next>sharp": "0.35.5", "gray-matter>js-yaml": "3.15.2", "mermaid>katex": "0.18.2" } }
```

## Tarefas do turborepo

O `turbo.json` define cinco tarefas:

```json
{
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["frontend/.next/**", "!frontend/.next/cache/**", "frontend/out/**", "dist/**"] },
    "lint": {},
    "typecheck": {},
    "test": { "dependsOn": ["^build"] },
    "dev": { "cache": false, "persistent": true }
  }
}
```

O que cada uma faz:

- **`build`** compila antes as dependências de workspace do pacote (`^build`). Guarda em cache as saídas do Next.js (`frontend/.next/**`, sem a pasta `cache`), a exportação estática (`frontend/out/**`) e `dist/**`.
- **`test`** também roda depois do build das dependências.
- **`lint`** e **`typecheck`** não dependem de outras tarefas.
- **`dev`** nunca usa cache e é um processo persistente.

A raiz expõe essas tarefas pelos scripts `turbo:build`, `turbo:lint`, `turbo:typecheck` e `turbo:test`, que executam `turbo run <tarefa>`. Os scripts sem o prefixo `turbo:`, como `build`, `typecheck` e `test`, fazem o trabalho a partir da raiz. Hoje, `turbo:build` e `turbo:test` não executam nada, porque nenhum pacote tem esses scripts. A página "Desenvolvimento, testes e publicação de versões" descreve cada script.

## Configuração TypeScript compartilhada

Todos os pacotes partem de `tsconfig.base.json`:

```json
{ "compilerOptions": { "target": "ES2022", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "resolveJsonModule": true, "isolatedModules": true, "module": "esnext", "moduleResolution": "bundler", "allowJs": false } }
```

O `frontend/tsconfig.json` estende esse arquivo e mapeia `@/*` para `./src/*`.

O script `typecheck` da raiz verifica os quatro projetos em sequência:

```bash
tsc --noEmit && tsc --noEmit -p frontend/tsconfig.json && tsc --noEmit -p tools/tsconfig.json && tsc --noEmit -p mcp/tsconfig.json
```

## Como os pacotes dependem uns dos outros

`@gitpagedocs/tools` fica na base. O frontend, o CLI e o MCP importam dele e de nenhum outro lugar quando precisam de lógica compartilhada. O CLI também inicia o servidor MCP com `gitpagedocs mcp start`.

```mermaid
flowchart TD
  CLI["cli/ · @gitpagedocs/cli<br/>bin gitpagedocs"]
  FE["frontend/ · @gitpagedocs/frontend<br/>visualizador Next.js"]
  MCP["mcp/ · @gitpagedocs/mcp<br/>servidor MCP"]
  TOOLS["tools/ · @gitpagedocs/tools<br/>núcleo compartilhado"]
  DOCS[("gitpagedocs/<br/>contrato do usuário")]
  LAYOUTS[("gitpagelayouts/<br/>layouts")]

  CLI -->|importa| TOOLS
  FE -->|"workspace:*"| TOOLS
  MCP -->|delega todas as ferramentas| TOOLS
  CLI -.->|"inicia (gitpagedocs mcp start)"| MCP
  CLI -->|escreve| DOCS
  CLI -->|"escreve (--layoutconfig)"| LAYOUTS
  FE -->|lê| DOCS
  FE -->|lê| LAYOUTS
```

### O núcleo `@gitpagedocs/tools`

O ponto de entrada `tools/src/index.ts` reexporta os módulos do núcleo:

| Grupo | Módulos |
| --- | --- |
| Contratos de porta (somente tipos) | `ports` |
| Núcleo transversal | `errors`, `logger`, `crypto`, `cache`, `security`, `config`, `constants`, `platform`, `i18n` |
| Sistema de IA | `ai` |
| Formato compacto de configuração | `config-format` (ícones e padrões de rota) |
| Modelos de layout | `layouts` |
| Serviços | `filesystem`, `documentation` |
| Recuperação de trechos do projeto | `retrieval` |

Os consumidores importam da raiz do pacote ou de um subcaminho. Eles dependem das interfaces de porta, nunca de adaptadores concretos de que não precisam.

Os subcaminhos seguros para o navegador permitem que o frontend leve só o que usa:

```ts
import { verifyDocAccess } from "@gitpagedocs/tools/crypto/web";
import { PROVIDER_CATALOG } from "@gitpagedocs/tools/ai";
import type { AIProvider, AiProviderId, Logger } from "@gitpagedocs/tools/ports";
import type { LanguageBundleMap, LanguageSettings } from "@gitpagedocs/tools/i18n";
```

Também existe `@gitpagedocs/tools/security/web`. O visualizador expande o formato compacto de configuração com `@gitpagedocs/tools/config-format`. A página "O pacote compartilhado @gitpagedocs/tools" descreve cada módulo.

## Dentro do CLI (`cli/`)

### Entrada

O bin `gitpagedocs` aponta para `cli/index.mjs`, que faz quatro coisas:

1. recusa um Node.js mais antigo que o mínimo do pacote;
2. registra o carregador TypeScript (`tsx`) no mesmo processo;
3. chama `main()` de `cli/src/main.ts`;
4. devolve o resultado como código de saída.

Nenhum segundo processo é iniciado.

```js
const { register } = await import("tsx/esm/api");
register();
const { main } = await import("./src/main.ts");
process.exitCode = await main(process.argv.slice(2));
```

### Arquivos centrais

- `cli/src/program.ts` declara todos os comandos e opções. É o inventário oficial: um teste unitário mantém a lista documentada igual a ele.
- `cli/src/run.ts` executa um comando e converte o resultado em código de saída: `0` concluído, `1` erro, `130` cancelado pela pessoa.
- `cli/src/flows/` reúne os passos que os comandos compartilham.
- `cli/src/publish/` faz a publicação: workflow, commit, push e configuração do Pages.
- `cli/src/commands/home.ts` gera a distribuição autônoma `--home`.

### Contexto injetável

Todo comando recebe um `CliContext` (`cli/src/context.ts`). Esse objeto reúne tudo o que o comando toca fora do próprio código. Cada parte pode ser substituída em um teste.

| Campo | O que representa |
| --- | --- |
| `cwd`, `env`, `homeDir` | O projeto, o ambiente e a pasta do CLI na home do usuário |
| `packageDir`, `version` | A pasta e a versão do pacote instalado |
| `out`, `prompter`, `terminal`, `input` | A saída, as perguntas, se há uma pessoa no terminal e o que chega por pipe |
| `store` | O arquivo `.gitpagedocsconfig` |
| `secrets` | Os segredos desta execução, apagados quando ela termina |
| `programs` | `git` e o GitHub CLI, executados no projeto |
| `fetch`, `now`, `progress` | Rede, relógio e indicador de progresso |
| `providers` | A fábrica dos adaptadores de provedor de IA |
| `generator` | O gerador que escreve o site inicial |
| `mcp` | O servidor MCP iniciado por stdio |

A função `mayAsk` decide se uma execução pode fazer perguntas:

- é preciso haver um terminal;
- `--interactive` liga as perguntas mesmo quando a configuração as desliga;
- `--no-interactive` ou `--yes` as desliga;
- sem nenhuma dessas opções, vale `config.interactive`.

### O gerador

`cli/generator.mjs` é a superfície do gerador vista pelos comandos. `generator.d.mts` tipa essa superfície. Ela reexporta peças das pastas `builders/`, `contracts/`, `data/` e `runtime/`:

| Pasta | Exportações |
| --- | --- |
| `builders/` | `buildConfigArtifacts`, `buildRootConfig`, `buildLanguageArtifacts`, `buildMdRoute`, `createThemeTemplate`, `resolveRenderingUrl`, `DEFAULT_RENDERING_URL` |
| `contracts/` | `DOC_VERSIONS`, `PACKAGE_VERSION`, `SUPPORTED_LANGUAGES`, `versionDocPath`, `layoutsArtifactPaths` |
| `data/` | `LAYOUTS`, `FALLBACK_LAYOUTS`, `DEFAULT_HIERARCHY` |
| `runtime/` | `writeConfigOnlyOutput` (escreve a saída), `ensureGitHubPagesWorkflow` (escreve o workflow), `normalizeToOutputPath`, `runExecutable`, `runExecutableCapture` |

O conteúdo das páginas geradas vem de `cli/content/`. Os textos de interface e a configuração padrão vêm de `cli/data/`.

O pacote publicado leva apenas uma lista fechada de arquivos:

- os pontos de entrada;
- `src/`;
- o gerador (`builders/`, `content/`, `contracts/`, `data/`, `runtime/`);
- o README.

O frontend Next.js **não** vai junto no pacote do CLI.

## Dentro do servidor MCP (`mcp/`)

`createServer` (`mcp/src/server.ts`) monta o servidor e registra os grupos de ferramentas e os recursos, todos sobre um `ServerContext`:

```ts
registerFilesystemTools(server, ctx);
registerAiTools(server, ctx);
registerDocsTools(server, ctx);
registerRetrievalTools(server, ctx);
registerResources(server, ctx);
```

O servidor se apresenta aos clientes como `gitpagedocs-mcp`, com a versão do pacote publicado.

O contexto é injetável. Assim, os testes de integração fornecem uma resolução de provedor determinística, sem acessar a rede.

As chaves dos provedores são lidas do ambiente do processo no momento em que uma chamada é montada. O servidor nunca as guarda. A página "Servidor MCP e suas ferramentas" detalha as ferramentas e os recursos.

## Dentro do visualizador (`frontend/`)

O app fica em `frontend/`, mas **é compilado a partir da raiz do repositório**. O motivo é que os carregadores da documentação encontram `gitpagedocs/` por `process.cwd()`.

O código segue o Feature-Sliced Design:

```text
frontend/src/
|-- app/          # App Router: [[...repo]], /ai, /code-studio, /introduction-guide, /source-viewer, layout, not-found
|-- page-slices/  # composições de página: code-studio, docs-route, introduction-guide, source-viewer
|-- processes/    # docs-loading, docs-routing, site-metadata, ai-chat-settings
|-- widgets/      # docs-shell, ai-chat-drawer, repository-source-browser, search-shell-*, not-found-shell
|-- features/     # ask-ai, ai-console, audio-player, video-playback, docs-access, seletores, …
|-- entities/     # docs (config/conteúdo/embed/layouts/tema), source-viewer
`-- shared/       # ui, lib, config, api
```

O `eslint.config.mjs` da raiz verifica, só com avisos, o sentido das importações:

```mermaid
flowchart LR
  app --> page-slices --> processes --> widgets --> features --> entities --> shared
```

O carregamento de uma rota de documentação está em `src/processes/docs-loading/load-docs-route-data.ts`. A função `loadDocsRouteData` faz o seguinte:

1. extrai dono, repositório e versão do caminho da URL (`parseRepoAndVersion`);
2. carrega os dados com `loadDocsData`;
3. decide mostrar a busca de repositórios em três casos: quando a home é a busca, quando o repositório pedido não usa o Git Page Docs ou quando a configuração não tem rotas.

A entidade `entities/docs` concentra o carregamento de configurações remotas, a resolução de temas, Markdown, paginação e links de versão. O carregador de configuração (`src/entities/docs/api/io/config-loader.ts`) procura os formatos nesta ordem:

```ts
CONFIG_EXTENSIONS = [".json", ".js", ".ts", ".xml", ".txt", ".ini"]  // base gitpagedocs/config
```

## Do CLI ao visualizador: o fluxo de dados

O CLI **escreve apenas dados**: `config.json`, `langs/`, `docs/` e `icon.svg`. Exceto com `--home`, ele nunca gera `index.html` nem `index.js`. Toda a apresentação é do visualizador, que lê a pasta `gitpagedocs/` como contrato.

```mermaid
sequenceDiagram
  participant P as Pessoa / CI
  participant C as CLI (gitpagedocs)
  participant T as @gitpagedocs/tools
  participant D as gitpagedocs/
  participant B as next build frontend
  participant V as Visualizador

  P->>C: gitpagedocs [opções] ou gitpagedocs ai
  C->>T: configuração, provedores de IA, segredos de sessão
  C->>D: config.json, langs/<lang>.json, icon.svg
  C->>D: docs/versions/<versão>/config.json + páginas .md
  P->>B: pnpm run build (ou o workflow do Pages)
  B->>D: lê a configuração e copia mídias e PDFs para os assets públicos
  B-->>V: exportação estática em frontend/out/ (GITHUB_ACTIONS=true)
  V->>D: carrega config.{json,js,ts,xml,txt,ini}, idiomas e versão
  V->>T: expande o formato compacto (config-format)
  V-->>P: página da documentação
```

### 1. O CLI escreve `gitpagedocs/`

- O comando sem argumentos escreve o site inicial, com os layouts oficiais.
- `gitpagedocs ai` e `gitpagedocs document` escrevem um site completo a partir do que o modelo de IA planejou, escreveu e traduziu.
- Com `--layoutconfig`, o CLI também escreve `gitpagelayouts/` (`config.json` e `templates/*.json`). O `config.json` do site passa a apontar para essa pasta por `layoutsConfigPath` e `layoutsConfigPathTemplates`.

### 2. O build lê `gitpagedocs/`

O script `build` da raiz encadeia três passos:

```bash
node cli/index.mjs --no-interactive   # gera gitpagedocs/
# copia gitpagedocs/icon.svg para frontend/public/icon.svg
next build frontend
```

Durante o dev e o build, o Next.js copia para os assets públicos os PDFs e os arquivos nativos de áudio e vídeo que estão em `gitpagedocs/`, e tudo o que está em pastas `downloads` e `home`. Essa cópia respeita o subcaminho do Pages.

Com `GITHUB_ACTIONS=true`, o build liga `output: "export"` e escreve `frontend/out/` com o caminho base do repositório. `GITHUB_REPOSITORY` e `GITHUB_SHA` informam ao site de qual repositório e de qual commit ele foi construído.

### 3. O visualizador mostra o site

O visualizador carrega a configuração e faz três ajustes:

- junta os textos de `langs/<lang>.json` em `site.langmenu` (`localizeConfig`);
- expande `site.icons` e `routeDefaults` do formato compacto;
- monta a rota pedida.

As chaves planas antigas de ícones são recusadas com uma tela de erro. Uma rota `/{owner}/{repo}/` carrega a pasta `gitpagedocs/` de outro repositório pela rede.

### 4. A publicação junta as duas pontas

O workflow `.github/workflows/gitpagedocs-pages.yml`, escrito pelo CLI em um projeto, roda no GitHub Actions e executa esta sequência:

1. clona o runtime oficial `git-page-docs`;
2. copia para dentro dele as pastas `gitpagedocs/` e `gitpagelayouts/` do projeto;
3. instala as dependências com lockfile congelado;
4. compila `frontend/` no ambiente do Pages;
5. move `frontend/out` para a pasta do artefato e acrescenta `.nojekyll`;
6. publica o resultado.

Um repositório que só contém documentação não precisa, portanto, do código do visualizador. A página "Publicação com GitHub Pages" detalha esse caminho.

```mermaid
flowchart LR
  subgraph Projeto do usuário
    G1[("gitpagedocs/")]
    L1[("gitpagelayouts/")]
    W["gitpagedocs-pages.yml"]
  end
  subgraph GitHub Actions
    R["clone do runtime git-page-docs"]
    BLD["build de frontend/"]
    OUT["frontend/out + .nojekyll"]
  end
  W --> R
  G1 --> R
  L1 --> R
  R --> BLD --> OUT --> PAGES["GitHub Pages"]
```

## Fontes de verdade e artefatos gerados

Vários arquivos do repositório são gerados. A edição deve ser feita sempre na fonte:

| O que se quer mudar | Onde editar | Como regenerar |
| --- | --- | --- |
| Textos de interface (`langmenu`) e configuração padrão | `cli/data/` | `pnpm run baseline:create`, depois copiar `gitpagedocs/` para `tools/gitpagedocs/` |
| Páginas Markdown em `gitpagedocs/docs/versions/<versão>/` | `cli/content/docs-{en,pt,es}.mjs` | `pnpm run baseline:create` |
| Regiões gerenciadas de README, CONTRIBUTING e SECURITY | `tools/src/documentation/sections.ts` | `node cli/index.mjs docs` |
| Catálogo de layouts | `gitpagelayouts/source/` (`config.json`, `base.json`, `layouts/<família>.json`) | `pnpm run layouts:sync` |

O `layouts:sync` regenera os seguintes arquivos:

- `gitpagelayouts/config.json`, o índice que todos os sites leem (não deve ser editado à mão);
- `gitpagelayouts/templates/`;
- os guias por layout em `gitpagelayouts/docs/`;
- o README do catálogo;
- os presets animados empacotados no CLI.

## Credenciais atravessando as superfícies

Nenhuma das três superfícies grava chaves de API em disco. Cada uma resolve a chave de um jeito:

| Superfície | Como a chave chega e onde fica |
| --- | --- |
| Site | Uma senha local deriva uma chave AES-256-GCM. O cofre fica cifrado na memória da página ou, com `site.aiChatEraseOnLock: false`, no `sessionStorage` da aba. |
| CLI | A chave é pedida por prompt mascarado ou lida da variável de ambiente do provedor. Fica selada em memória durante a execução e é apagada no fim. |
| MCP | A chave é lida do ambiente do processo a cada chamada e nunca é guardada. |

As três usam o mesmo núcleo de IA de `@gitpagedocs/tools`. Nos três casos, a chave vai em um cabeçalho da requisição, nunca na URL.

## Compatibilidade

As versões oficiais começam em `0.0.1`. Configurações e dados a partir dessa versão precisam continuar compatíveis, e por isso a pasta `gitpagedocs/` é tratada como um contrato estável. Formatos anteriores (linha 1.1.x) não são suportados.

O harness de smoke com baseline de bytes protege esse contrato em cada mudança. A página "Desenvolvimento, testes e publicação de versões" descreve como ele funciona.
