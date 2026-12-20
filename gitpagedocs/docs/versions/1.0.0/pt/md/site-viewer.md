# O visualizador do site: busca, navegação, idiomas e senha

O visualizador mostra no navegador a documentação que o CLI escreve na pasta `gitpagedocs/`. É o pacote privado `@gitpagedocs/frontend`, na pasta `frontend/` do monorepo, feito com Next.js 15 (App Router), React 19 e TypeScript. Ele lê `config.json`, os arquivos de idioma e as configurações de versão, monta o menu e mostra cada página com seus contêineres. Também controla quem pode ver cada rota e, se configurado, pede uma senha antes de mostrar qualquer conteúdo.

Esta página explica o que o visitante encontra no site: a página inicial de busca, os endereços, a navegação, os idiomas, as versões e o acesso. Temas e fundos animados, o chat de IA e os tipos de conteúdo têm páginas próprias: **Temas, layouts e fundos animados**, **Chat de IA no site e console /ai** e **Conteúdo das páginas: Markdown, HTML, vídeo, áudio e outros contêineres**.

## Dois modos de site: busca de repositórios ou documentação

O mesmo visualizador funciona de dois modos:

- **Busca de repositórios**: a página inicial pede um dono e um repositório do GitHub e abre a documentação desse repositório. É o modo do site oficial, `https://vidigal-code.github.io/git-page-docs/`.
- **Documentação de um projeto**: a página inicial já é a documentação, e cada versão também tem um endereço próprio, `/v/<versão>/`.

O modo é decidido no build pela variável `GITPAGEDOCS_REPOSITORY_SEARCH`. A regra está em `frontend/src/shared/lib/repository-search/is-repository-search-enabled.ts`:

| `GITPAGEDOCS_REPOSITORY_SEARCH` | `GITHUB_ACTIONS` | Página inicial |
| --- | --- | --- |
| `false` | qualquer valor | documentação do projeto |
| `true` | qualquer valor | busca de repositórios |
| ausente | `true` (build do GitHub Pages) | busca de repositórios |
| ausente | ausente ou outro valor | documentação do projeto |

Mesmo com a busca ligada, a página inicial mostra a documentação quando `site.repositorySearchHome` é `false` e nos builds do GitHub Pages de projetos que não são o `git-page-docs`.

O workflow de publicação que o CLI escreve gera o site de um projeto com `GITPAGEDOCS_REPOSITORY_SEARCH=false`, ou seja, no modo documentação.

Para experimentar os dois modos localmente, rode na raiz do repositório:

```bash
pnpm dev        # busca de repositórios em http://localhost:3000/git-page-docs/
pnpm dev:e2e    # abre direto a documentação local
```

Você também pode fixar o modo no arquivo `frontend/.env`, criado a partir de `frontend/.env.example`:

```env
GITPAGEDOCS_REPOSITORY_SEARCH=true
GITPAGEDOCS_PATH=
```

| Variável | Uso |
| --- | --- |
| `GITPAGEDOCS_REPOSITORY_SEARCH` | `true` mostra a busca na página inicial; `false` abre a documentação |
| `GITPAGEDOCS_PATH` | Subcaminho opcional do endereço, no desenvolvimento local (`localhost:3000/<path>`) e no GitHub Pages (`/<repo>/<path>`) |

O visualizador é sempre construído a partir da raiz do repositório. Assim os carregadores encontram `gitpagedocs/` por meio de `process.cwd()`.

## A busca de repositórios

No modo de busca, a página inicial mostra um formulário com dois campos e um botão:

- **dono** (`id="repo-owner"`), por exemplo `Vidigal-code`;
- **repositório** (`id="repo-name"`), por exemplo `git-page-docs`;
- **buscar**, que abre a documentação desse repositório em `/{owner}/{repo}/`.

Os rótulos e os textos de ajuda dos campos vêm dos textos de interface do idioma ativo.

O visitante leva o tema escolhido para a documentação de destino, incluindo o modo claro ou escuro, desde que o catálogo do destino tenha esse tema. Se não tiver, valem o tema e o modo padrão configurados no destino. O botão de pausa do fundo animado fica no cabeçalho da página de busca.

Três páginas avulsas existem só nesse modo:

- `/introduction-guide`, o guia de introdução;
- `/code-studio`, o editor de exemplos de código;
- `/source-viewer`, o navegador de código de um repositório, descrito em [Visualizador de código avulso](#visualizador-de-código-avulso).

O console de IA `/ai` também é uma rota avulsa. Ele tem página própria: **Chat de IA no site e console /ai**.

## Rotas e parâmetros de URL

### Estrutura dos caminhos

| Caminho | O que abre |
| --- | --- |
| `/` | Busca de repositórios (no modo de busca) ou a documentação do projeto |
| `/{owner}/{repo}/` | Documentação de `owner/repo`, na versão padrão |
| `/{owner}/{repo}/v/{version}/` | Documentação de `owner/repo`, numa versão fixa |
| `/v/{version}/` | Documentação do próprio projeto, numa versão fixa |
| `/source-viewer/{owner}/{repo}/tree/{branch}/{caminho}` | Visualizador de código avulso (só no modo de busca) |
| `/code-studio` | Editor de exemplos de código (só no modo de busca) |
| `/introduction-guide` | Guia de introdução (só no modo de busca) |
| `/ai` | Console de IA |
| `/introduction-guide` | Guia de introdução (somente no modo de busca) |

O visualizador lê o endereço sempre a partir do subcaminho em que o site está publicado. Por exemplo, um site publicado com `--path docs` lê a parte do endereço que vem depois de `/<repo>/docs`. Um endereço fora desse subcaminho não aponta para nenhum repositório. A versão vem do segmento `/v/<versão>/` ou, na falta dele, do parâmetro `version`.

### Páginas geradas no build estático

No modo documentação, o build gera uma página para cada versão listada em `versionControl.versions` de `config.json`, no formato `/v/<versão>/`. Fora do GitHub Pages, gera também os caminhos `/{owner}/{repo}/` e `/{owner}/{repo}/v/<versão>/` do repositório indicado em `site.projectLink` ou em `package.json`.

No build do GitHub Pages, o endereço de um repositório não é gerado de antemão. O GitHub Pages responde a esses endereços com a página 404, e essa página lê o endereço e abre a documentação. No modo de busca, o build gera apenas a página inicial.

### Parâmetros de consulta

| Parâmetro | Valores | Efeito |
| --- | --- | --- |
| `lang` | um idioma do site, como `pt` | Idioma da interface e do conteúdo |
| `theme` | id de layout, por exemplo `aurora-dark` | Tema ativo; sempre aparece na URL |
| `modetheme` | `dark`, `light` | Modo do tema (legado; `theme` tem precedência) |
| `version` | por exemplo `0.0.22` | Versão (alternativa ao caminho `/v/...`) |
| `menu` | um idioma do site, como `pt` | Idioma usado para localizar a página; use com `id` ou `name` |
| `id` | id da rota, por exemplo `1` | Abre a página pelo id da rota |
| `name` | slug, por exemplo `getting-started` | Abre a página pelo nome do arquivo |
| `mdfull` | um idioma do site, como `pt` | Markdown em tela cheia |
| `htmlfull` | um idioma do site, como `pt` | HTML de uma entrada de `routesHtml` em tela cheia |
| `file` | caminho, junto com `mdfull` ou `htmlfull` | Arquivo mostrado em tela cheia |
| `videofull` | um idioma do site, como `pt` | Vídeo em tela cheia |
| `audiofull` | um idioma do site, como `pt` | Áudio em tela cheia |
| `slug` | id do vídeo ou áudio, junto com `videofull` ou `audiofull` | Identifica a mídia |
| `only` | `md`, `source-viewer`, `html`, `video`, `audio`, `pdf`, `mmd`, `code`, `downloads`, `home`, `links` | Mostra só esse conteúdo, sem o resto do site; use com `menu` e `id` |
| `authRoles` | lista separada por vírgulas | Papéis acrescentados à sessão (veja [Rotas autorizadas](#rotas-autorizadas)) |
| `#id-do-titulo` | âncora | Rola até um título do Markdown |

### Exemplos

```text
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/?lang=en
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en
https://vidigal-code.github.io/git-page-docs/v/0.0.22/?lang=en
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/?lang=en&version=0.0.22
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&menu=en&id=1
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&menu=en&name=getting-started
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&menu=en&id=1#prerequisites
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?mdfull=en&file=gitpagedocs/docs/versions/0.0.22/en/md/getting-started.md
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?videofull=en&id=8
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?audiofull=en&slug=0w80F8FffQ4
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&theme=aurora-light
```

A âncora de um título é o texto do título em minúsculas, sem pontuação e com os espaços trocados por `-`. Assim, `## Prerequisites` vira `#prerequisites`.

### Tela cheia pela URL

Os parâmetros `videofull`, `audiofull` e `htmlfull` abrem o vídeo, o áudio ou o HTML num painel que cobre a página. O botão de expandir do contêiner pede a tela cheia nativa do navegador quando ela está disponível. Escape ou os controles do navegador fecham a tela cheia, e a URL é atualizada. Se a tela cheia nativa não estiver disponível ou for negada, o mesmo conteúdo se expande dentro da página, com um botão de fechar, e Escape continua funcionando. Ao abrir e fechar, o arquivo selecionado e a mesma instância do player ou do iframe são mantidos.

Um contêiner também oferece um link para abrir só aquele conteúdo numa nova aba, com o rótulo `openContentOnly` ("Open only this content in a new tab"). Quando o conteúdo não pode ser mostrado, a aba exibe o rótulo `contentOnlyUnavailable`.

### Visualizador de código avulso

O visualizador de código imita a navegação de repositórios do GitHub:

- um cabeçalho com o repositório e a branch;
- trilha de pastas e tabelas de diretório;
- pastas expansíveis na barra lateral;
- o README da raiz logo abaixo da listagem.

Ao selecionar um arquivo, o código ou a prévia do Markdown ocupa o painel principal.

```text
https://vidigal-code.github.io/git-page-docs/source-viewer/Vidigal-code/git-page-docs/tree/main/frontend/src
```

Ao lado do link para o GitHub há um botão de voltar (rótulo `sourceViewerBackLabel`). Ele volta à raiz do site e mantém a aparência atual, por exemplo `/?theme=skyline-dark&modetheme=dark`.

## Como a casca da documentação decide o que mostrar

O componente `DocsShell` (`frontend/src/widgets/docs-shell/docs-shell.tsx`) recebe os dados carregados e decide o que aparece na tela. Primeiro, a senha da documentação. Depois, a visualização avulsa de um único conteúdo. Por fim, a casca completa com barra lateral, conteúdo e sobreposições.

```mermaid
flowchart TD
    A[Endereço visitado] --> B{Modo de busca e caminho /}
    B -- sim --> S[Formulário de busca: dono + repositório]
    S --> C
    B -- não --> C[Carrega config.json, idiomas e configuração da versão]
    C --> D{site.docsAccess ativo?}
    D -- carregando --> L[Tela vazia com as cores do tema]
    D -- bloqueado --> G[Portão de senha em tela cheia]
    G -- senha ou chave privada correta --> E
    D -- desbloqueado ou desativado --> E{Visualização avulsa pedida?}
    E -- sim --> V[Só o conteúdo pedido]
    E -- não --> F[Casca: barra lateral, conteúdo, rodapé, sobreposições]
    F --> R{Rota acessível?}
    R -- não --> P[Primeira página acessível]
    R -- sim --> X[Página pedida]
```

Se a página pedida não for acessível com as credenciais atuais, a casca mostra a primeira página acessível. Ao trocar de página, a janela rola suavemente até o topo.

## Navegação

### Menu lateral, trilha e cadeado

A barra lateral mostra o menu montado a partir dos `menusHeader*` da versão:

- **Seções aninhadas.** Os `submenus` podem ter vários níveis, sem limite de profundidade. Uma seção pai pode ter um documento próprio: clicar no título abre esse documento, e a seta ao lado expande os filhos. `site.nestedMenusEnabled: false` mostra todos os destinos numa lista plana.
- **Trilha de navegação (breadcrumb).** A trilha fica acima do documento, e cada ancestral leva ao seu documento. Ela é controlada por `routeGuide`, com precedência rota > padrões da versão > site.
- **Barra recolhida.** A barra lateral pode ser recolhida para um trilho estreito. No celular, o menu abre numa gaveta.
- **Cadeado de navegação.** Com o cadeado aberto, Anterior e Próximo centralizam o item ativo dentro da barra lateral ou da gaveta, dentro do alcance de rolagem disponível. Abrir o menu, destravá-lo ou redimensionar a janela também centraliza o item. O documento não rola junto com o menu. Com o cadeado fechado, o menu mantém a posição.

Com o cadeado aberto, cada troca de página volta a centralizar o item ativo no menu. Entre uma troca e outra, e com o cadeado fechado, a rolagem manual é preservada. A preferência do cadeado é guardada por site.

### Anterior, Próximo e voltar ao topo

O rodapé do documento mostra Anterior (`documentPrevious`, ícone `LuChevronLeft`) e Próximo (`documentNext`, ícone `LuChevronRight`). Eles seguem a ordem linear do menu e pulam as rotas que o visitante não pode abrir. O rodapé aparece quando há mais de um destino, e a direção indisponível fica desativada.

A posição do grupo Anterior, Próximo e Voltar ao topo é definida em `config.json`:

```json
{ "site": { "documentNavigation": { "position": "center" }, "backToTop": { "enabled": true, "minPageHeightViewports": 3 } } }
```

- `documentNavigation.position` aceita `left`, `center` ou `right`. O padrão é `center`, que também vale para um valor ausente ou inválido.
- A seta de voltar ao topo só aparece numa página rolável com pelo menos `minPageHeightViewports` alturas de tela. O valor deve ser um número finito maior que 1; caso contrário, vale `3`. `enabled: false` esconde a seta.

### Navegação rápida (Ctrl+K)

Ctrl+K, ou ⌘K no macOS, abre uma caixa de busca com todos os destinos do menu e os itens dos contêineres paginados. Escolher um item paginado abre esse arquivo no contêiner a que ele pertence. A caixa mostra dicas de teclado para navegar, selecionar e fechar com Esc. `site.activeNavigation` controla, de forma independente, o botão de navegação rápida e o atalho Ctrl+K.

### Modo foco

O modo foco abre o Markdown da página num diálogo de leitura. Ele só aparece em páginas que têm um documento Markdown; rotas só de mídia, de código ou sem tradução não oferecem o botão. É ativado com `site.focusMode.enabled`, e as demais chaves de `site.focusMode` ligam e desligam, de forma independente, as funções abaixo:

- copiar e baixar o código-fonte Markdown (a cópia sempre cobre o documento inteiro);
- navegação por seções;
- navegação por documentos.

O modo foco tem oito botões: primeiro, anterior, próximo e último documento, e primeiro, anterior, próxima e última seção. Cada opção de navegação controla seu grupo de quatro botões. Ao trocar de documento, o leitor continua aberto e recomeça na primeira seção. Com `sectionNavigationEnabled: false`, o documento inteiro fica visível de uma vez.

Os blocos Markdown autorizados de uma página composta aparecem em ordem, e a paginação dos contêineres Markdown continua disponível dentro do modo foco. A narração lê apenas a seção mostrada e para ao trocar de seção ou de documento, ou ao entrar e sair do modo foco.

Abrir a navegação rápida, os links da versão, o painel de informações ou o modo foco fecha os outros painéis que estiverem abertos.

### Ícones dos controles

Os controles de idioma, tema, versão, foco, Ctrl+K e do rodapé usam ícones por padrão. Cada um é configurado em `site.icons` com `tag`, `size`, `colorDark` e `colorLight`. `reactIcon: false` troca o ícone pelo texto traduzido. Numa configuração compacta, os valores omitidos vêm de `icons.defaults`:

```json
{ "site": { "icons": { "defaults": { "reactIcon": true, "size": "22px" }, "versionSelector": { "reactIcon": false } } } }
```

## Seletor de idioma

O seletor de idioma aparece quando há mais de um idioma disponível. Em telas com mouse, é uma lista suspensa que abre ao passar o ponteiro; em telas pequenas, é um diálogo centralizado. Ele segue as cores do tema ativo. Na lista, cada opção mostra o nome do idioma; no diálogo, também o código em maiúsculas (`EN`, `PT`, `ES`).

Os idiomas são ligados e desligados em `site.languages`, na ordem em que aparecem no menu:

```json
{ "site": { "languages": { "en": true, "pt": true, "es": false } } }
```

Um idioma com `false` some do seletor e seus textos não são carregados, mesmo que os documentos dele existam. Os textos da interface de cada idioma ficam em `gitpagedocs/langs/<lang>.json`. Para criar um idioma novo, veja **A pasta gitpagedocs/: config.json, idiomas, versões e páginas**.

O idioma também pode ser escolhido pela URL, com `?lang=pt`. A escolha do visitante é guardada no navegador, por site.

## Seletor de versão e links da versão

O seletor de versão lista os `id` de `versionControl.versions`. Ele fica escondido quando há no máximo um `id` distinto: entradas com o mesmo `id` são unificadas, e vale a primeira. Os seletores de idioma e de tema não dependem da quantidade de versões.

O ícone padrão é `LuGitBranch`. Com `reactIcon: false`, o botão mostra o texto da versão selecionada. O nome acessível do seletor é traduzido, e a dica de ferramenta mostra a versão selecionada.

Ao escolher uma versão:

1. a escolha é gravada no `localStorage`, numa chave própria do site;
2. o visualizador vai para o endereço da versão, `/v/<versão>/` ou `/{owner}/{repo}/v/<versão>/`.

O parâmetro `?version=` também seleciona a versão.

O botão de links da versão abre um diálogo com os links de **Branch**, **Release** e **Commit** da versão ativa. Os links vêm dos campos `branch`, `release` e `commit` de cada entrada de `versionControl.versions`:

- os grupos vazios são omitidos, e sem nenhum link o botão não aparece;
- listas longas rolam dentro do diálogo;
- Tab, Shift+Tab e Enter navegam pelos links, e Escape fecha o diálogo;
- cada link abre numa nova aba com `noopener noreferrer` e não troca a versão selecionada.

A aparência do botão é configurada em `site.icons.versionLinks`.

## Rotas autorizadas

Uma rota autorizada só aparece para quem cumpre suas exigências: uma chave de acesso, papéis ou um login externo. A configuração fica em cada versão, em `gitpagedocs/docs/versions/<versão>/config.json`, com a seção `auth` no topo e um campo `authorization` em cada rota:

```json
{ "auth": { "accessKeys": { "docs-key": "open-gitpagedocs-docs" }, "providers": [{ "type": "authjs", "enabled": true, "sessionEndpoint": "/api/auth/session" }, { "type": "jwt", "enabled": true, "tokenStorageKey": "git-page-docs:jwt-token" }] }, "routesMd": [{ "id": 6, "path": { "en": "gitpagedocs/docs/versions/0.0.22/en/md/authorized-routes.md" }, "authorization": { "accessKeyId": "docs-key", "requiredRoles": ["maintainer"], "requireExternalAuth": true, "allowedProviders": ["authjs", "jwt"] } }] }
```

| Chave | Efeito |
| --- | --- |
| `auth.accessKeys` | Ids de chave e o segredo esperado de cada um |
| `auth.rolesStorageKey` | Chave do `localStorage` com a lista inicial de papéis |
| `auth.providers` | Provedores externos: `authjs`, `clerk`, `firebase`, `jwt` |
| `authorization.enabled` | `false` libera a rota mesmo com outras exigências |
| `authorization.accessKeyId` | Exige uma chave de `auth.accessKeys` |
| `authorization.requiredRoles` | Exige todos os papéis listados |
| `authorization.requireExternalAuth` | Exige um provedor externo autenticado |
| `authorization.allowedProviders` | Lista dos provedores aceitos nesta rota |

### Ordem da verificação

A verificação para no primeiro motivo de recusa:

1. Sem `authorization`, ou com `enabled: false`, a rota é liberada.
2. Com `accessKeyId`, a chave precisa já ter sido desbloqueada.
3. Com `requiredRoles`, a sessão precisa ter **todos** os papéis listados. A comparação ignora maiúsculas e espaços nas pontas.
4. Com `requireExternalAuth: true` ou `allowedProviders` não vazio, pelo menos um provedor habilitado em `auth.providers` precisa estar autenticado. Se `allowedProviders` tiver itens, um desses provedores autenticados precisa estar na lista.

O menu esconde as rotas que o visitante não pode abrir. Quando um link da capa abre uma rota com chave de acesso ainda não desbloqueada, o navegador pede a chave (rótulo `authEnterAccessKeyFor`, "Enter access key for '{accessKeyId}':"). Se a chave estiver certa, o id fica salvo no `localStorage` em `git-page-docs:route-auth:keys:<nome-do-site>` e a rota abre. Em qualquer outra recusa, um alerta mostra o motivo:

| Motivo | Rótulo em `langmenu` |
| --- | --- |
| falta a chave de acesso | `authAccessDenied` |
| faltam papéis | `authMissingRoles` |
| provedor não permitido nesta rota | `authProviderNotAllowed` |
| falta autenticação externa | `authExternalRequired` |

Os quatro rótulos aceitam `{titleSuffix}`, que é trocado pelo título da rota entre parênteses.

### De onde vêm os papéis

Os papéis da sessão são a união, em minúsculas e sem repetição, de três fontes:

- a lista JSON guardada no `localStorage` em `auth.rolesStorageKey` ou, sem essa chave, em `git-page-docs:route-auth:roles:<nome-do-site>`;
- o parâmetro de URL `authRoles`, por exemplo `?authRoles=maintainer,editor`;
- os papéis dos provedores autenticados.

Nos provedores, os papéis são lidos do caminho indicado em `rolesClaimPath`. Sem esse campo, ou se o caminho estiver vazio, o visualizador procura em `roles`, `role`, `user.roles`, `user.role`, `app_metadata.roles`, `publicMetadata.roles` e `claims.roles`. O valor pode ser uma lista ou um texto separado por vírgulas ou espaços.

`<nome-do-site>` é `site.name` em minúsculas, com os espaços trocados por `-`.

### Como cada provedor é reconhecido

| `type` | Considera autenticado quando |
| --- | --- |
| `authjs` | `GET` em `sessionEndpoint` (padrão `/api/auth/session`), com cookies, responde com `user`, `expires` ou `authenticated: true` |
| `clerk` | `window.Clerk.user` existe; os papéis vêm do usuário e de `sessionClaims` |
| `firebase` | `window.__GITPAGEDOCS_FIREBASE_USER__` existe, ou há um token JWT legível no `localStorage` em `tokenStorageKey` (padrão `git-page-docs:firebase-token`) |
| `jwt` | Há um token no `localStorage` em `tokenStorageKey` (padrão `git-page-docs:jwt-token`). Com `sessionEndpoint`, o token é enviado como `Authorization: <authHeaderPrefix> <token>` (prefixo padrão `Bearer`) e a resposta precisa ser bem-sucedida. Sem `sessionEndpoint`, basta o conteúdo do token ser decodificável |

Um provedor com `enabled: false` nunca conta como autenticado. As rotas que o visitante não pode abrir ficam fora do menu. No site de exemplo, as rotas de vídeo `id=8` a `id=10` ficam escondidas até o login, e a `id=11` não tem `authorization` e aparece para todos.

> Toda essa verificação acontece no navegador. Os papéis podem vir da URL e do `localStorage`, e sem `sessionEndpoint` o token JWT é apenas decodificado, sem verificar a assinatura. Use as rotas autorizadas para organizar o que cada público vê. Para conteúdo confidencial, use hospedagem privada com controle de acesso no servidor.

## Senha da documentação

A senha da documentação bloqueia o site inteiro atrás de uma tela que pede uma credencial. Ela é criada no projeto com o CLI:

```bash
gitpagedocs password
```

O comando funciona assim:

1. Precisa de um terminal e de um site já escrito pelo `gitpagedocs`.
2. Pede a senha, com no mínimo 4 caracteres, e a confirmação. Se as duas forem diferentes, nada é alterado.
3. Calcula duas chaves a partir da senha: `privateKey = SHA256(senha)` e `publicKey = SHA256(privateKey)`.
4. Grava apenas a chave pública em `site.docsAccess`, no `config.json`.
5. Mostra a chave privada uma única vez, para você guardar. Ela também abre a documentação.

A senha em si nunca é gravada. O resultado em `config.json` fica assim:

```json
{ "site": { "docsAccess": { "enabled": true, "publicKey": "<sha256 da chave privada>" } } }
```

### O que o visitante vê

O bloqueio só fica ativo quando `enabled` é `true` **e** `publicKey` não está vazio. Nos demais casos, a documentação fica aberta.

Com o bloqueio ativo, a casca mostra um diálogo modal em tela cheia com um título, uma descrição, um campo de senha e o botão de desbloquear. O visitante pode digitar a **senha** ou a **chave privada**. A função `verifyDocAccess` de `@gitpagedocs/tools/crypto/web` calcula o SHA-256 do que foi digitado e, se preciso, o SHA-256 desse resultado. Depois compara com a chave pública, em tempo constante. Uma credencial errada mostra a mensagem de erro, e o botão fica desativado enquanto o campo está vazio.

Os textos do diálogo vêm dos arquivos de idioma, assim como os do botão de cadeado:

- diálogo de senha: título, descrição, texto de ajuda do campo, botão de desbloquear e mensagem de credencial errada (`docsAccessGateTitle`, `docsAccessGateDescription`, `docsAccessInputPlaceholder`, `docsAccessUnlockBtn`, `docsAccessWrongCredential`);
- botão de cadeado: dica, título e descrição da confirmação, e botões de confirmar e cancelar (`docsAccessLockTooltip`, `docsAccessBlockPopupTitle`, `docsAccessBlockPopupDesc`, `docsAccessBlockConfirmBtn`, `docsAccessBlockCancelBtn`).

### Desbloqueio guardado e novo bloqueio

Depois do desbloqueio, o navegador guarda no `localStorage`, em `git-page-docs:docs-access:<nome-do-site>`, apenas a **chave pública**. A senha e a chave privada nunca são guardadas. Se a chave pública do `config.json` mudar, por exemplo porque você rodou `gitpagedocs password` de novo, o valor guardado deixa de valer e a tela de senha volta.

Com o bloqueio ativo, a barra lateral mostra um botão de cadeado. Ele pede confirmação e então apaga o desbloqueio guardado, voltando à tela de senha. A narração e o restante da casca só funcionam com a documentação desbloqueada.

Para remover a proteção, mude `site.docsAccess.enabled` para `false` no `config.json`.

> A senha da documentação é um bloqueio de exibição feito no navegador. Os arquivos de um repositório público e os arquivos estáticos do site continuam acessíveis a quem souber o endereço. Para conteúdo confidencial, use hospedagem privada com controle de acesso no servidor.
