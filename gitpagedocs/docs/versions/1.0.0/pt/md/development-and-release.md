# Desenvolvimento, testes e publicação de versões

Esta página é para quem trabalha no código do Git Page Docs. Ela cobre o caminho que uma mudança percorre até ser publicada:

1. preparar o ambiente;
2. rodar o visualizador e o CLI a partir do checkout;
3. verificar a mudança com tipos, lint, testes unitários, testes de ponta a ponta e testes smoke;
4. passar pela integração contínua;
5. publicar os pacotes no npm.

A organização das pastas `frontend/`, `cli/`, `tools/` e `mcp/` está descrita em **Arquitetura do monorepo**. Esta página trata só das ferramentas de trabalho.

## Preparar o ambiente

O repositório é um monorepo pnpm + turbo. Ele tem quatro workspaces:

| Workspace | Conteúdo |
| --- | --- |
| `frontend/` | Visualizador Next.js |
| `cli/` | Pacote publicado `@gitpagedocs/cli`, que fornece o comando `gitpagedocs` |
| `tools/` | Núcleo compartilhado `@gitpagedocs/tools` |
| `mcp/` | Servidor `@gitpagedocs/mcp` |

Requisitos:

- **Node.js 22.12.0 ou mais novo**. É o valor de `engines.node` na raiz e em `cli/package.json`. A integração contínua usa o Node 24.
- **pnpm 10.33.2**. É a versão declarada em `packageManager`.

```bash
git clone https://github.com/Vidigal-code/git-page-docs.git
cd git-page-docs
pnpm install
```

O `package.json` da raiz fixa algumas dependências transitivas com `pnpm.overrides`: `next>postcss`, `next>sharp`, `gray-matter>js-yaml` e `mermaid>katex`. Mantenha essas entradas ao atualizar dependências.

## Scripts do monorepo

Todos os scripts ficam no `package.json` da raiz e rodam com `pnpm run <script>`.

### Rodar e construir

| Script | O que faz |
| --- | --- |
| `dev` | Inicia `next dev frontend` com `GITPAGEDOCS_REPOSITORY_SEARCH=true`, ou seja, com a busca de repositórios. O `predev` copia antes `gitpagedocs/icon.svg` para `frontend/public/icon.svg`. |
| `dev:e2e` | Executa `predev` e inicia o servidor de desenvolvimento com `GITPAGEDOCS_REPOSITORY_SEARCH=false`, que mostra a documentação local. |
| `dev:e2e:guide` | Executa `predev` e inicia o servidor em modo de busca, com `GITPAGEDOCS_DIST_DIR=.next-guide`. O Playwright usa esse servidor para o guia de introdução. |
| `clean` | Apaga `frontend/.next`. |
| `build` | Roda `node cli/index.mjs --no-interactive` para criar o que falta no site do repositório, copia `icon.svg` e executa `next build frontend`. A exportação para o Pages também precisa do ambiente de build dela. |
| `start` | Roda `build` (pelo `prestart`) e depois `next start frontend` com a busca de repositórios ligada, em `http://localhost:3000/git-page-docs/`. |
| `gitpagedocs` | Executa o CLI do checkout: `node cli/index.mjs`. |
| `gitpagedocs:home` | Executa o CLI com `--home`. |
| `layouts:sync` | Junta as fontes de `gitpagelayouts/source/` em `gitpagelayouts/config.json`, gera `templates/` e a documentação de `gitpagelayouts/` e compila os presets no CLI. Os detalhes estão em **Temas, layouts e fundos animados**. |

Para passar opções ao CLI do checkout, escreva-as depois do nome do script, sem `--`:

```bash
pnpm run gitpagedocs doctor
pnpm run gitpagedocs config keys
```

O servidor MCP também pode ser iniciado a partir do checkout:

```bash
node --import tsx mcp/src/bin.ts
```

### Verificar

| Script | O que faz |
| --- | --- |
| `typecheck` | Roda `tsc --noEmit` na raiz e em `frontend/`, `tools/` e `mcp/`, cada um com o seu `tsconfig.json`. |
| `typecheck:strict-unused` | Roda `tsc --noEmit --noUnusedLocals --noUnusedParameters`, que acusa variáveis e parâmetros sem uso. |
| `lint` | Roda `eslint .` no projeto inteiro. |
| `lint:src` | Roda o ESLint só em `frontend/src/**/*.{ts,tsx}`. |
| `test:unit` | Roda `vitest run`. |
| `test:cov` | Roda `vitest run --coverage`. |
| `test:e2e` | Roda `playwright test`. |
| `test:ci` | Roda os oito smoke, sem a verificação de baseline. |
| `smoke:all` | Roda os oito smoke e depois `baseline:check`. |
| `test` | Mesmo que `smoke:all`. |
| `baseline:create` | Grava um novo snapshot de baseline e regenera as baselines do visualizador. |
| `baseline:check` | Compara os artefatos gerados com o snapshot. |
| `baseline:site` | Regenera só as baselines do visualizador. |
| `turbo:build`, `turbo:lint`, `turbo:typecheck`, `turbo:test` | Executam `turbo run <tarefa>` nos workspaces. |
| `publish:all` | Publica os workspaces no npm. Veja a seção sobre publicação. |

## Regras de lint

A configuração fica em `eslint.config.mjs`. Ela parte de `next/core-web-vitals`, com `rootDir` em `frontend/`.

O lint ignora o que é gerado:

- `node_modules`, `.next`, `.next-guide` e `.next-validation-*`;
- `out`, `coverage`, `.scannerwork` e `*.tsbuildinfo`.

As regras de `no-restricted-imports` geram avisos e protegem as fronteiras entre módulos.

No `frontend/src`, cada camada só pode importar das camadas abaixo dela e pela API pública de cada fatia (`@/<camada>/<fatia>`). Importações profundas como `@/widgets/x/y` são proibidas.

| Camada | O que não pode importar |
| --- | --- |
| `app` | Importações profundas de qualquer fatia |
| `page-slices` | `app` e importações profundas |
| `processes` | `app`, `page-slices` e importações profundas, exceto `@/entities/*/server` |
| `widgets` | `app`, `page-slices`, `processes`, e entidades ou features por caminho profundo |
| `features` | Tudo acima de `entities`, e entidades por caminho profundo |
| `entities` | Camadas superiores |
| `shared` | Qualquer outra camada |

No CLI:

- os módulos de `cli/src/{ai,config,info,logging,publish,site,ui,update}` não podem depender de `commands`, `flows`, `program`, `run` nem `main`;
- `cli/src/flows` não pode depender de um comando, nem de `program`, `run` ou `main`.

Nos smoke, os scripts de `tools/smoke/` devem usar os contratos estáveis de `cli/contracts`. Eles não devem importar `cli/src`, `cli/data`, `cli/builders` nem `cli/runtime`.

## Testes unitários e de integração com Vitest

O Vitest roda os arquivos `*.test.ts` e `*.test.tsx` de quatro pastas:

- `tools/tests/`
- `mcp/tests/`
- `cli/tests/`
- `frontend/tests/`

```bash
pnpm run test:unit   # todos os testes
pnpm run test:cov    # com cobertura
```

Configuração em `vitest.config.ts`:

| Ajuste | Valor | Motivo |
| --- | --- | --- |
| `environment` | `node` | Ambiente padrão. Os testes que renderizam usam jsdom e Testing Library. |
| `maxWorkers` | o menor entre 8 e o número de núcleos | As suítes com jsdom usam muita CPU. Um worker por núcleo, numa máquina grande, estoura o tempo limite. |
| `testTimeout` | `20_000` ms | Suítes que renderizam o shell da documentação ou executam o git levam segundos. |
| `oxc.jsx` | `runtime: "automatic"`, `importSource: "react"` | O `tsconfig` mantém `jsx: "preserve"` para o Next.js, e o Vitest precisa de uma transformação JSX real. |
| alias `@` | `frontend/src` | É o mesmo alias usado pelo visualizador. |

### Cobertura

A cobertura usa o provedor `v8` com o relatório `text-summary`.

- **Medido:** `tools/src/**/*.ts`, `cli/**/*.{ts,mts,mjs}`, `frontend/src/**/*.ts` e `mcp/src/**/*.ts`.
- **Excluído:** os `index.ts` de `tools/src`, os contratos de tipo em `tools/src/ports/`, os próprios testes, os `.d.ts`, `cli/tests/` e `cli/node_modules/`.

Só o núcleo compartilhado tem piso obrigatório. Se `tools/src/**/*.ts` ficar abaixo destes valores, o comando falha:

```json
{ "lines": 80, "functions": 80, "statements": 80, "branches": 70 }
```

Os componentes de interface (`.tsx`) não entram na cobertura. Quem os testa é o Playwright.

### Ferramentas de teste do CLI

Os testes do CLI executam os comandos de verdade. O que o comando usa de fora é trocado por substitutos que gravam tudo o que acontece. Esses substitutos ficam em `cli/tests/support/`:

| Módulo | Substitui | Para que serve |
| --- | --- | --- |
| `test-context.ts` | o contexto do CLI | `testContext(scene)` monta um projeto em pasta temporária (`my-project`) com uma pasta `.gitpagedocs` própria. Para isso, aponta `GITPAGEDOCS_CONFIG_DIR` para ela. `run(context, ...args)` executa os argumentos como se fossem digitados depois de `gitpagedocs`. |
| `scripted-prompter.ts` | as perguntas do terminal | `ScriptedPrompter` responde cada pergunta pelo início do texto dela. Uma pergunta sem resposta prevista faz o teste falhar. `inTurn(...)` dá respostas diferentes à mesma pergunta, em sequência. |
| `scripted-provider.ts` | um provedor de IA | `ScriptedProvider` responde segundo palavras do prompt de sistema e grava as requisições (`requests`) e as configurações usadas (`configs`). |
| `scripted-model.ts` | um modelo | `ScriptedModel` faz o mesmo no nível de `CompletionRequest`. |
| `fake-web.ts` | a rede | `FakeWeb` responde a cada endereço a partir de uma tabela. Endereços fora da tabela recebem 404. `networkFailure()` simula uma falha de `fetch`. |
| `recorded-programs.ts` | git e GitHub CLI | `RecordedPrograms` grava cada comando executado. `changes` lista só os que alteram algo: `init`, `add`, `commit`, `push` e `api`. |
| `memory-output.ts` | a saída | `MemoryOutput` guarda o que foi escrito em `text` (saída padrão), `notices` (saída de erro) e `screen` (as duas na ordem em que aparecem). |
| `scripted-input.ts` | teclado e pipe | `ScriptedInput` fornece o texto recebido por pipe e as linhas digitadas. `CTRL_C` simula um Ctrl+C. |
| `temp-folder.ts` | o sistema de arquivos | `tempFolder()` cria uma pasta apagada ao fim do teste. `writeFiles`, `readJson` e `readText` leem e escrevem nela. |
| `documented-site.ts` | dados de exemplo | `siteTarget()` e `documentation()` fornecem um site e uma documentação de duas páginas, em `pt` e `en`. |

Por padrão, `testContext` simula um terminal com uma pessoa (`terminal: true`) e usa a versão `9.9.9` e a data `2026-12-19T12:00:00.000Z`. No lugar do git, usa `noRepository()`: uma pasta que não é um repositório git. O gerador do site inicial também é substituído por uma versão pequena, que escreve só o `config.json` e a configuração da versão mais nova.

Um teste nesse estilo fica assim (ajuste o caminho de importação à pasta do teste):

```ts
import { expect, it } from "vitest";
import { run, testContext } from "./support/test-context";

it("lista as chaves da configuração", async () => {
  const context = await testContext({ terminal: false });
  await run(context, "config", "keys");
  expect(context.out.text).toContain("config.ai.timeout");
  expect(context.programs.changes).toEqual([]);
});
```

## Testes de ponta a ponta com Playwright

Os testes de `e2e/` verificam o visualizador num navegador. Cada spec roda em uma configuração desktop e em uma mobile, o que também confere que a página não transborda na horizontal.

```bash
pnpm exec cross-env PORT=3100 pnpm run test:e2e
```

`PORT` define a porta do primeiro servidor (padrão `3000`). O segundo servidor usa `PORT + 1`. O comando acima usa as portas 3100 e 3101.

### Os dois servidores

O `playwright.config.ts` sobe dois servidores `next dev`:

1. **Servidor da documentação**, na porta `PORT`. Roda com `GITPAGEDOCS_REPOSITORY_SEARCH=false`, numa pasta de fixture preparada por `e2e/fixtures/repository-links-config`.
2. **Servidor do guia**, na porta `PORT + 1`. É iniciado com `pnpm dev:e2e:guide`, em modo de busca de repositórios, porque o guia de introdução só existe nessas builds. O Playwright espera a rota `/introduction-guide/` responder, e essa espera já compila a rota antes do primeiro teste.

Os dois servidores rodam com `GITPAGEDOCS_BASE_PATH` vazio. Assim, um `GITPAGEDOCS_PATH` local não monta o app num subcaminho. Cada servidor tem até 360 segundos para subir: num checkout novo, cada um compila separadamente, e a rota do guia já levou cerca de cinco minutos. Fora da CI, um servidor que já esteja rodando é reaproveitado (`reuseExistingServer`).

### Projetos

| Projeto | Dispositivo | Specs |
| --- | --- | --- |
| `desktop` | Desktop Chrome | Todos, exceto os do guia |
| `mobile` | Pixel 5 | Todos, exceto os do guia e os marcados com `@pointer` |
| `guide-desktop` | Desktop Chrome | Specs do guia, no servidor do guia |
| `guide-mobile` | Pixel 5 | Specs do guia, no servidor do guia |

As specs do guia são as cujos nomes correspondem a:

- `introduction-guide`, `introduction-guide-numerals` e `introduction-guide-video`;
- `code-studio`;
- `search-shell-mobile-controls`;
- `markdown-source-preview` e `markdown-diagrams-source`;
- `source-viewer-large-file`;
- `theme-background-performance`.

Para que uma spec nova rode no servidor do guia, adicione o nome dela a essa lista em `GUIDE_SPEC`.

Testes de mouse e roda do mouse devem levar a etiqueta `@pointer` no título, porque um dispositivo de toque não tem nenhum dos dois.

Outros ajustes:

- um worker, sem paralelismo (`fullyParallel: false`);
- 60 segundos por teste;
- uma nova tentativa (`retries: 1`), que absorve a primeira compilação do servidor de desenvolvimento;
- trace gravado na nova tentativa (`trace: "on-first-retry"`).

Os testes Playwright **não rodam na integração contínua**. Nos runners, o `next dev` não sobe a tempo dentro da espera do `webServer`, porque a compilação a frio da rota `[[...repo]]` é grande, e o job ficaria instável. Rode-os localmente antes de abrir um pull request que mexa na interface.

## Testes smoke

Os smoke são uma barreira de regressão do CLI, dos contratos, do núcleo e do MCP. Nenhum deles usa a rede nem chaves de API.

```bash
pnpm run smoke:all   # os oito smoke e a verificação de baseline
pnpm run test:ci     # os oito smoke, como na CI
```

| Script | Arquivo | O que verifica |
| --- | --- | --- |
| `smoke:cli` | `tools/smoke/cli-smoke.mjs` | Reescreve o site do repositório e confere os artefatos (detalhes abaixo). |
| `smoke:commands` | `tools/smoke/cli-commands-smoke.mjs` | Executa como processo real todo comando que não pergunta, não publica e não usa a rede, menos `docs` e `config language(s)`, e confere a saída (detalhes abaixo). |
| `smoke:flags` | `tools/smoke/flag-contract.mjs` | Confere o contrato de opções e comandos do `--help` e as recusas (detalhes abaixo). |
| `smoke:core` | `tools/smoke/core-selftest.ts` | Criptografia (vetor SHA-256 de `"abc"`, cifrar e decifrar, senha errada), cofre cifrado, mascaramento de segredos no logger e expiração do cache. |
| `smoke:ai` | `tools/smoke/ai-selftest.ts` | Os 14 provedores do catálogo, a fábrica, o registro de modelos (padrão do Anthropic: `claude-opus-5-5`), o streaming de cada família com um `fetch` falso e os cabeçalhos de autenticação. |
| `smoke:secweb` | `tools/smoke/security-web-selftest.ts` | `WebCryptoService`, o cofre sobre um Web Storage falso e o mapeamento de provedores antigos (`claude` → `anthropic`). |
| `smoke:mcp` | `mcp/smoke/mcp-selftest.ts` | Autoteste do servidor MCP. |
| `smoke:docs` | `tools/smoke/docs-selftest.ts` | O marcador de regiões gerenciadas, o `DocUpdater` numa pasta temporária, as seções determinísticas e o contrato de rotas e menus da versão gerada. |

Detalhes dos três primeiros:

- **`smoke:cli`** confere que existem `gitpagedocs/config.json` e `icon.svg`, que `site.languages` liga `en`, `pt` e `es` nessa ordem, e que cada arquivo de idioma tem pelo menos 100 chaves em `langmenu` e as seções `notFound`, `navigation` e `footer`. Em cada versão, confere `routesMd`, `routesHtml` e `routesPdf`, e que o PDF do guia começa com `%PDF-`.
- **`smoke:commands`** executa `version`, `doctor`, `provider`, `models` e `info`, e o ciclo `config set`, `get`, `show --json` e `clear`. Também confere as recusas sem terminal de `chat` e `password`. Os comandos que perguntam ou publicam (`ai`, `chat`, `password`, `deploy`, `pages`, `update`, `mcp`) são cobertos pelos testes Vitest do CLI.
- **`smoke:flags`** confere que o `--help` lista cada opção e comando. Opções removidas, como `--build`, `--serve`, `--full`, `--ai`, `--pages-actions`, `--user`, `init` e `providers`, devem ser recusadas pelo nome, com código de saída 1.

Os smoke que executam o comando `gitpagedocs` usam `isolatedCli()`, de `tools/smoke/_cli-process.mjs`. Ele cria uma pasta temporária para a configuração (`GITPAGEDOCS_CONFIG_DIR`) e outra para o projeto, define `CI=true` e apaga as duas ao final. Assim, os smoke nunca tocam o `.gitpagedocsconfig` de quem os executa.

A saída tem uma linha por verificação, `ok` ou `FAIL`. Qualquer falha encerra o processo com código 1:

```text
[smoke:commands] the configuration file
  ok   config prints the defaults while there is no file
  ok   config path prints where the file is
...
[smoke:commands] OK - the commands of the CLI answer as documented.
```

## A baseline dos artefatos gerados

A baseline acusa qualquer mudança não intencional no que o CLI gera. O snapshot fica em `tools/smoke/baseline.snapshot.json` e guarda o hash SHA-256 destes arquivos:

- `gitpagedocs/config.json`;
- `gitpagedocs/langs/en.json`, `pt.json` e `es.json`;
- `gitpagedocs/docs/versions/<versão>/config.json`, para cada versão de `DOC_VERSIONS` (`cli/contracts/doc-versions.mjs`), de `0.0.59` a `0.0.9`.

```mermaid
flowchart LR
  check[pnpm run baseline:check] --> write[Reescreve o site do repositório]
  write --> hash[Calcula o SHA-256 de cada alvo]
  hash --> compare{Igual ao snapshot?}
  compare -- sim --> ok[OK - generated artifacts match baseline snapshot]
  compare -- não --> fail[Lista arquivo, hash esperado e atual; código de saída 1]
```

Quando um arquivo diverge, `baseline:check` mostra os dois hashes:

```text
[baseline:check] Regression detected in generated artifacts:
- gitpagedocs/config.json
  expected: <hash do snapshot>
  current : <hash novo>
```

Se a mudança foi intencional (uma chave nova, um texto traduzido, uma versão nova da documentação), grave uma nova baseline e faça commit dela junto com a mudança:

```bash
pnpm run baseline:create
```

O `baseline:create` faz duas coisas:

1. reescreve o site e grava o snapshot novo;
2. executa `tools/gen-site-baseline.mjs`.

Esse segundo script gera dois arquivos para o visualizador:

- `frontend/src/shared/config/site-baseline.json`, com a seção `site` e o `langmenu`;
- `frontend/src/shared/config/translations-baseline.json`, com a seção `translations`.

O visualizador mescla essas baselines por baixo de qualquer configuração carregada. Assim, um `config.json` antigo, sem os campos novos de `site`, sem a pasta `langs/` ou sem `translations`, herda os valores da versão atual. `site.languages` e `site.supportedLanguages` ficam de fora de propósito, para não religar um idioma que um site desligou. Rode `pnpm run baseline:site` sempre que `gitpagedocs/` mudar e só as baselines do visualizador precisarem ser atualizadas.

## Integração contínua

O workflow `.github/workflows/ci.yml` roda em três situações:

- a cada push em `main` e `dev`;
- em todo pull request;
- manualmente, por `workflow_dispatch`.

Ele tem um único job, `verify`, em `ubuntu-latest`, com Node 24 e cache do pnpm:

```bash
pnpm install --frozen-lockfile
pnpm run typecheck    # frontend, tools e mcp
pnpm run lint
pnpm run test:cov     # Vitest com o piso de cobertura de tools/src
pnpm run test:ci      # os oito smoke
pnpm run build        # com GITPAGEDOCS_REPOSITORY_SEARCH=false
```

Reproduza a mesma sequência localmente antes de abrir um pull request. Acrescente `pnpm run baseline:check`, que a CI não executa, e os testes Playwright se a mudança tocar a interface.

## Publicação no npm

Três pacotes são publicados: `@gitpagedocs/tools`, `@gitpagedocs/mcp` e `@gitpagedocs/cli`. Todos ficam na mesma versão: em 0.0.59, a raiz e o `cli/package.json` estão em `0.0.59`, e o CLI depende de `@gitpagedocs/tools` e `@gitpagedocs/mcp` em `^0.0.59`.

```mermaid
flowchart TD
  push([Push em main]) --> read[Lê a versão de cli/package.json]
  read --> view{"@gitpagedocs/cli@versão já está no registro?"}
  view -- sim --> skip[Nada a publicar]
  view -- não --> token{NPM_TOKEN configurado?}
  token -- não --> error[Erro com as instruções do token]
  token -- sim --> install[pnpm install --frozen-lockfile]
  install --> types[pnpm run typecheck]
  types --> tests[pnpm run test:ci]
  tests --> stage["npm stage publish --access public<br/>em tools, mcp e cli"]
  stage --> approve([Um mantenedor aprova em npmjs.com: versão publicada])
```

### O workflow `npm-publish.yml`

O workflow `.github/workflows/npm-publish.yml` roda a cada push em `main` e manualmente. Execuções simultâneas entram em fila no grupo `npm-publish`.

O workflow só envia os pacotes quando a versão de `cli/package.json` ainda não está no registro. Ele faz essa verificação com `npm view "@gitpagedocs/cli@${VERSION}" version`. Um push que não muda a versão não envia nada. O site no GitHub Pages é publicado de novo mesmo assim, pelo workflow `gitpagedocs-pages.yml`.

Depois da instalação, da checagem de tipos e de `test:ci`, o workflow deixa `tools`, `mcp` e `cli` em espera no npm, nessa ordem, com `npm stage publish --access public`. Um pacote que já está no registro, ou que já espera aprovação, fica como está.

Uma versão em espera ainda não pode ser instalada. Ela é publicada quando um mantenedor a aprova em npmjs.com, na aba **Staged Packages** das configurações da conta, com autenticação de dois fatores.

### O segredo `NPM_TOKEN`

A publicação precisa do segredo de repositório `NPM_TOKEN`. Sem ele, o job para e explica como criá-lo:

1. Em npmjs.com, abra a foto do perfil e vá em **Access Tokens** › **Generate New Token**.
2. Crie um token granular com a permissão **Read and write (stage only)** para os pacotes `@gitpagedocs`.
3. No GitHub, adicione o token em **Settings** › **Secrets and variables** › **Actions** › **New repository secret**, com o nome `NPM_TOKEN`.

Esse token expira. Quando expirar, gere outro e atualize o segredo.

### Lançar uma versão

1. Atualize a versão dos workspaces, as dependências entre eles, `cli/contracts/doc-versions.mjs` e o lockfile.
2. Registre a versão em `CHANGELOG.md`, no formato `## 0.0.59 - 2026-12-20 - título`.
3. Rode `pnpm run baseline:create` e copie `gitpagedocs/` para `tools/gitpagedocs/`.
4. Rode a verificação completa: `typecheck`, `lint`, `test:cov` e `smoke:all`.
5. Faça push em `main`. O workflow deixa os três pacotes em espera.
6. Aprove os três em npmjs.com, na aba **Staged Packages** das configurações da conta.

A partir de uma máquina com acesso ao npm, os pacotes também podem ser publicados diretamente:

```bash
pnpm run publish:all
```

### Depreciar versões

O workflow manual `.github/workflows/npm-deprecate.yml` marca como depreciadas versões já publicadas de `@gitpagedocs/tools`, `@gitpagedocs/mcp` e `@gitpagedocs/cli`. Ele usa o mesmo `NPM_TOKEN` e recebe duas entradas:

| Entrada | Obrigatória | Conteúdo |
| --- | --- | --- |
| `versions` | sim | Versões separadas por vírgula, por exemplo `1.1.70,1.1.71` |
| `message` | não | Mensagem de depreciação. O padrão é `Superseded by the 0.0.1 stable line. Install the latest @gitpagedocs/cli.` |

Para cada pacote e cada versão, o workflow roda `npm deprecate`. Versões que não existem no registro são puladas.

Ao contrário de `unpublish`, a depreciação mantém as versões instaláveis e pode ser desfeita: rode o workflow de novo com a mensagem vazia.
