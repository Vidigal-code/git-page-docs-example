# A pasta gitpagedocs/: config.json, idiomas, versões e páginas

A pasta `gitpagedocs/` é o contrato entre o seu projeto e o visualizador do Git Page Docs. O CLI `gitpagedocs` escreve nela, e o site lê dela, somente **dados**: a configuração do site, os textos da interface por idioma, o ícone e as versões da documentação. O CLI nunca gera `index.html` nem `index.js`: quem desenha as páginas é o visualizador.

Esta página descreve cada arquivo da pasta, as chaves que eles aceitam, o formato compacto em que o CLI os escreve, o arquivo `gitpagedocsconfig` que muda o nome da pasta e o que acontece com o que você escreveu quando o CLI escreve o site de novo.

## Estrutura da pasta

```text
gitpagedocs/
  config.json                      # configuração do site: site + versionControl
  langs/
    en.json                        # textos da interface em inglês (langmenu + translations)
    pt.json
    es.json
  icon.svg
  docs/
    versions/
      0.0.59/
        config.json                # configuração da versão: rotas, menus, ordem
        en/
          md/getting-started.md    # páginas Markdown
          html/...                 # páginas HTML
          mmd/...                  # diagramas
          code/...                 # programas
          pdfs/...                 # PDFs
          audio/...                # áudio
          downloads/...            # listas de arquivos para baixar
          home/...                 # capa
          links/...                # listas de links
        pt/...
        es/...
      0.0.58/
      ...
```

Dentro da pasta de cada idioma de uma versão, os arquivos ficam separados pelo tipo do conteúdo. O caminho de um arquivo segue sempre a forma:

```text
gitpagedocs/docs/versions/<versão>/<idioma>/<tipo>/<arquivo>
```

em que `<tipo>` é `md`, `html`, `mmd`, `code`, `pdfs`, `audio`, `downloads`, `home` ou `links`. Por exemplo, o guia em PDF incluído na versão atual fica em `gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf`.

Os caminhos escritos dentro das configurações começam sempre com `gitpagedocs/`, mesmo quando a pasta tem outro nome no seu projeto: nesses caminhos, `gitpagedocs` representa a pasta da documentação (veja [O arquivo gitpagedocsconfig](#o-arquivo-gitpagedocsconfig)).

O diagrama mostra como os arquivos se referenciam:

```mermaid
flowchart TD
  P["gitpagedocsconfig (raiz do projeto, opcional)"] -->|nomeia a pasta| C
  C["gitpagedocs/config.json"] -->|site.languages| L["langs/&lt;idioma&gt;.json"]
  C -->|site.iconPath| I["icon.svg"]
  C -->|"versionControl.versions[].path"| V["docs/versions/&lt;versão&gt;/config.json"]
  V -->|"routesMd[].path"| M["&lt;idioma&gt;/md/*.md"]
  V -->|"routesPdf[].pdf.pathPdf"| F["&lt;idioma&gt;/pdfs/*.pdf"]
  V -->|outras listas routes*| O["html/, mmd/, code/, audio/, ..."]
  C -->|layoutsConfigPath| G["gitpagelayouts/config.json (layouts locais)"]
```

## Formatos aceitos para a configuração

A configuração principal é procurada nesta ordem, e o primeiro arquivo encontrado é usado:

| Arquivo | Como é lido |
| --- | --- |
| `config.json` | JSON |
| `config.js` | O literal de `export default`, lido como dado |
| `config.ts` | O literal de `export default`, lido como dado |
| `config.xml` | Elementos XML como chaves |
| `config.txt` | Linhas `caminho.da.chave = valor` |
| `config.ini` | Linhas `chave = valor` agrupadas em `[seções]` |

O CLI sempre escreve `config.json`; os outros formatos são lidos, mas nunca reescritos por ele.

Nenhum script é executado, a não ser no build do site, que executa o `config.js` ou o `config.ts` principal. De um `.js`, `.mjs` ou `.ts` só se lê o literal atribuído a `export default`, que pode vir direto, envolvido numa chamada de função auxiliar ou através de uma constante:

```ts
const config = defineConfig({
  site: { name: "Meu projeto", defaultLanguage: "pt" },
});
export default config;
```

Expressões de template (`${...}`) não são aceitas. Um arquivo pode ter até 200.000 caracteres e até 32 níveis de aninhamento.

As outras formas seguem estas regras:

- **XML**: não aceita declaração de tipo de documento (`<!DOCTYPE`). Um elemento só com texto é um valor, um elemento só com `<item>` é uma lista, e os demais são objetos. O atributo `type` força `string`, `list` ou `object`.
- **`.txt` e `.ini`**: cada linha tem a forma `site.footerEnabled = true`. Linhas que começam com `#` ou `;` são comentários. No `.ini`, `[site]` coloca as chaves seguintes dentro de `site`, e `[]` volta ao topo.

Em todos os formatos, um valor que o JSON entende (`true`, `10`, `"texto"`, `[...]`) é lido como JSON, e qualquer outro texto é lido como está.

### Uma configuração em vários arquivos: `extends`

Qualquer arquivo de configuração pode nomear outros em `extends`, com um caminho ou uma lista de caminhos. Os arquivos nomeados são lidos e juntados na ordem em que aparecem, e as chaves do próprio arquivo são aplicadas por último. Um arquivo nomeado pode, por sua vez, estender outros.

```json
{ "extends": ["site-base.json", "versions.ini"], "site": { "name": "Meu projeto" } }
```

A junção segue três regras:

- objetos são juntados chave a chave;
- listas são concatenadas, uma depois da outra;
- qualquer outro valor substitui o anterior.

Os arquivos nomeados precisam estar dentro da pasta do arquivo que os nomeia. Caminhos absolutos, endereços e `..` são recusados. O visualizador aceita no máximo 4 níveis de `extends` e 128 arquivos por configuração. Um arquivo que estende a si mesmo é reportado.

## config.json: a configuração do site

O `config.json` da raiz da pasta tem duas partes:

- `site`: a aparência e o comportamento do site;
- `versionControl`: a lista de versões da documentação.

Abaixo, um trecho no formato compacto em que o CLI o escreve:

```json
{
  "site": {
    "name": "Git Page Docs",
    "defaultLanguage": "en",
    "languages": { "en": true, "pt": true, "es": true },
    "hideThemeSelector": false,
    "defaultTheme": "aurora-dark",
    "defaultThemeMode": "dark",
    "icons": {
      "defaults": { "reactIcon": true, "colorDark": "currentColor", "colorLight": "currentColor", "size": "22px" },
      "navMenuOpen": { "tag": "LuMenu" }
    },
    "layoutsConfigPathOfficial": true,
    "repositorySearchHome": true,
    "rendering": "https://your-user.github.io/your-repository/",
    "aiChatEnabled": true,
    "docsAccess": { "enabled": false, "publicKey": "" }
  },
  "versionControl": {
    "updateDateFormat": { "pt": "dd/MM/yyyy", "en": "MM/dd/yyyy", "es": "dd/MM/yyyy" },
    "versions": [
      { "id": "0.0.59", "path": "gitpagedocs/docs/versions/0.0.59/config.json", "updateDate": "2026-12-06" }
    ]
  }
}
```

### Chaves de `site`

A tabela mostra os valores que o CLI escreve num site novo.

| Chave | Valor gerado | Para que serve |
| --- | --- | --- |
| `name` / `headerName` | `"Git Page Docs"` | Nome do site e do cabeçalho |
| `defaultLanguage` | `"en"` | Idioma em que o site abre |
| `languages` | `en`, `pt`, `es` ativos | Idiomas registrados e ligados (veja [Idiomas](#idiomas-sitelanguages-e-langs)) |
| `hideThemeSelector` | `false` | Esconde o seletor de tema |
| `defaultTheme` / `defaultThemeMode` | `"aurora-dark"` / `"dark"` | Tema e modo iniciais |
| `iconPath` | `"/icon.svg"` | Ícone do site |
| `projectLink` | link do repositório | Link do projeto no cabeçalho |
| `rendering` | `https://<owner>.github.io/<repo>/` | Endereço público do site |
| `repositorySearchHome` | `true` | A página inicial é a busca de repositórios |
| `layoutsConfigPathOfficial`, `layoutsConfigPathOfficialUrl`, `layoutsConfigPathTemplatesOfficial`, `layoutsConfigPath`, `layoutsConfigPathTemplates` | conforme o modo de layouts | De onde vêm os layouts (veja *Temas, layouts e fundos animados*) |
| `backgroundEffects` | `{ enabled: true, overrides: { accessibility: { showPauseButton: true } }, themes: {} }` | Fundos animados |
| `backToTop` | `{ enabled: true, minPageHeightViewports: 3 }` | Seta de voltar ao topo |
| `documentNavigation` | `{ position: "center" }` | Posição de Anterior/Próximo |
| `containerPagination`, `containerBackToTop`, `markdownMarkers` | objetos | Paginação, topo dos contêineres e marcadores |
| `activeNavigation` | `true` | Navegação rápida e Ctrl+K |
| `focusMode` | `enabled`, `copyEnabled`, `downloadEnabled`, `sectionNavigationEnabled`, `documentNavigationEnabled`, todos `true` | Modo foco |
| `nestedMenusEnabled` | `true` | Menus aninhados ou planos |
| `routeGuide` | `true` | Trilha de navegação (*breadcrumbs*) |
| `routeGuideBrandPositionDefault` / `routeGuideBrandContainerTopDefault` | `"center"` / `false` | Posição do índice de títulos; com `true` no segundo, ele fica acima do conteúdo |
| `pdf` | `enabled`, `previewEnabled`, `downloadEnabled`, `openInNewTabEnabled`, todos `true` | Ações de PDF |
| `accessibility` | `{ enabled: true, narration: { enabled: true, defaultRate: 1, defaultVolume: 1 } }` | Narração nativa |
| `footerEnabled`, `footerLinkName`, `footerLinkUrl`, `footerDateMode`, `footerDateCustom` | `true`, `"GitPageDocs"`, link, `"browser"`, `""` | Rodapé |
| `audioPlayerEnabled`, `audioAutoPlayOnLoad`, `audioLoopEnabled`, `audioSequentialPlayback`, `audioPopoverHideSource`, `audioPopoverShowMinutes`, `audioTracks` | `true`, `false`, `false`, `false`, `false`, `true`, duas faixas | Rádio do cabeçalho |
| `mediaExclusivePlayback` | `true` | Só um som toca por vez |
| `aiChatEnabled`, `aiChatAutoLockSeconds`, `aiChatEraseOnLock` | `true`, `10`, `true` | Chat de IA (veja *Chat de IA no site e console /ai*) |
| `docsAccess` | `{ enabled: false, publicKey: "" }` | Senha da documentação, escrita por `gitpagedocs password` |
| `tocScrollMaxHeightDesktop` / `tocScrollMaxHeightMobile` | `"min(65vh, 400px)"` / `"min(45vh, 280px)"` | Altura do sumário |

Os endereços gerados dependem de `--owner` e `--repo`:

- `rendering` é `https://<owner>.github.io/<repo>/`. Para o repositório chamado `<owner>.github.io`, é a raiz `https://<owner>.github.io/`. Sem repositório, fica o site oficial.
- `layoutsConfigPath` aponta, em modo de layouts locais, para `https://github.com/<owner>/<repo>/blob/HEAD/gitpagelayouts/config.json`. Sem repositório, aponta para o caminho relativo `gitpagelayouts/config.json`.

### Ícones no formato compacto: `site.icons`

Cada controle do site (menu, seletores, PDF, chat, áudio, ...) tem um ícone configurável. Para não repetir os mesmos valores em cada ícone, eles ficam todos em `site.icons`:

- `defaults` guarda os valores comuns: `reactIcon`, `colorDark`, `colorLight`, `size`, `imgDark`, `imgLight`, `imgWidth`, `imgHeight`;
- cada ícone escreve o seu `tag` e só o que difere dos padrões;
- `null` remove um campo herdado de `defaults`.

```json
"icons": {
  "defaults": { "reactIcon": true, "colorDark": "currentColor", "colorLight": "currentColor", "size": "22px" },
  "navMenuOpen": { "tag": "LuMenu" },
  "versionLinks": { "tag": "LuGitBranch" },
  "pdfDownload": { "tag": "LuDownload", "reactIcon": false }
}
```

Com `reactIcon: false`, o controle mostra o texto traduzido ou a imagem configurada no lugar do ícone. Os nomes dos ícones começam com letra minúscula, como `navMenuOpen`, `pdfOpenInNewTab` e `backgroundAnimationPause`.

### `versionControl`: as versões

`versionControl.updateDateFormat` diz, para cada idioma, como mostrar a data de uma versão. Os tokens aceitos são `yyyy`, `yy`, `MMMM`, `MMM`, `MM`, `M`, `dd`, `d`, `HH`, `H`, `mm` e `ss`; texto entre aspas simples é copiado como está.

Cada item de `versionControl.versions` descreve uma versão:

| Chave | Para que serve |
| --- | --- |
| `id` | Número da versão, mostrado no seletor |
| `path` | Configuração da versão, por exemplo `gitpagedocs/docs/versions/0.0.59/config.json` |
| `projectLink` | Link do repositório |
| `previewProject` | Link de prévia do projeto |
| `updateDate` | Data em ISO (`"2026-12-06"`), formatada por idioma |
| `branch`, `release`, `commit` | Listas de `{ "name", "url" }`; um texto com um único endereço também é aceito, e uma lista vazia esconde a categoria |
| `sourceViewer`, `sourceViewerPath` | Visualizador de código da versão; em repositórios de usuário, `sourceViewerPath` usa `.../tree/HEAD` |

Uma versão com links nomeados:

```json
{ "id": "0.0.16", "path": "gitpagedocs/docs/versions/0.0.16/config.json", "branch": [{ "name": "main", "url": "https://github.com/Vidigal-code/git-page-docs/tree/main" }], "release": [{ "name": "v0.0.16", "url": "https://github.com/Vidigal-code/git-page-docs/releases/tag/v0.0.16" }], "commit": [] }
```

O seletor de versão só aparece quando a lista tem dois ou mais `id` distintos. Entradas com o mesmo `id` contam uma vez só, e a primeira prevalece.

## A configuração de uma versão

Cada `docs/versions/<versão>/config.json` diz o que a versão mostra: as rotas (as páginas), os menus que levam a elas e a ordem dos tipos de conteúdo. As chaves de nível superior são:

| Tipo de conteúdo | Lista de rotas | Lista de menus | Chave em `hierarchyPage` / `hierarchyMenu` |
| --- | --- | --- | --- |
| Markdown | `routesMd` | `menusHeaderMd` | `md` |
| Visualizador de código | `routesSourceViewer` | `menusHeaderSourceViewer` | `sourceViewer` |
| HTML | `routesHtml` | `menusHeaderHtml` | `html` |
| Vídeo | `routesVideo` | `menusHeaderVideo` | `video` |
| Áudio | `routesAudio` | `menusHeaderAudio` | `audio` |
| PDF | `routesPdf` | `menusHeaderPdf` | `pdf` |
| Mermaid | `routesMmd` | `menusHeaderMmd` | `mmd` |
| Código | `routesCode` | `menusHeaderCode` | `code` |
| Downloads | `routesDownloads` | `menusHeaderDownloads` | `downloads` |
| Capa | `routesHome` | `menusHeaderHome` | `home` |
| Links | `routesLinks` | `menusHeaderLinks` | `links` |

Além delas, a configuração da versão aceita:

- `auth`: as chaves de acesso e os provedores das rotas autorizadas;
- `pages`: páginas compostas de blocos ordenados;
- `hierarchyPage` e `hierarchyMenu`: a ordem dos tipos de conteúdo na página e no menu;
- `routeDefaults`: os valores comuns a todas as rotas, descritos logo abaixo.

Cada tipo de rota e contêiner é descrito em *Conteúdo das páginas: Markdown, HTML, vídeo, áudio e outros contêineres*.

Uma rota Markdown liga um `id` a um arquivo por idioma. A entrada de menu correspondente traz, por idioma, um `title` e um `pathClick`:

```json
{
  "routesMd": [
    { "id": 1, "title": { "pt": "Primeiros passos", "en": "Getting Started" }, "path": { "pt": "gitpagedocs/docs/versions/1.0.0/pt/md/getting-started.md", "en": "gitpagedocs/docs/versions/1.0.0/en/md/getting-started.md" } }
  ],
  "menusHeaderMd": [
    { "id": 1, "pt": { "title": "Primeiros passos", "pathClick": "gitpagedocs/docs/versions/1.0.0/pt/md/getting-started.md" }, "en": { "title": "Getting Started", "pathClick": "gitpagedocs/docs/versions/1.0.0/en/md/getting-started.md" } }
  ]
}
```

O `pathClick` aceita três formas:

- o caminho de um arquivo;
- `page:<id>`, que abre a página de uma rota;
- `url:<endereço>`, que abre a página da rota HTML que tem esse `url`.

Um item de menu pode ter `submenus`, sem limite de profundidade.

### `routeDefaults`: o formato compacto das rotas

As rotas compartilham muitos ajustes: o CSS do título e da descrição, posições, visibilidade, margens, `blockLink` e `browseAll`. No formato compacto, esses valores ficam uma vez só em `routeDefaults`, e cada rota guarda apenas o que é seu:

```json
{
  "routeDefaults": { "titlePosition": "center", "titleIsVisible": true, "descriptionPosition": "center", "descriptionIsVisible": true, "fullscreenEnabled": true, "blockLink": true, "browseAll": false },
  "routesMd": [
    { "id": 1, "path": { "en": "gitpagedocs/docs/versions/1.0.0/en/md/getting-started.md" } },
    { "id": 2, "path": { "en": "gitpagedocs/docs/versions/1.0.0/en/md/overview.md" }, "titlePosition": "left" }
  ]
}
```

Ao carregar a configuração, o visualizador expande `site.icons` e `routeDefaults` (módulo `@gitpagedocs/tools/config-format`). Um valor escrito na própria rota vence o de `routeDefaults`.

## Chaves de formatos anteriores

Algumas chaves usadas por versões antigas do projeto mudaram de nome. O visualizador **não desenha** uma configuração que ainda tenha uma delas: em vez disso, mostra as chaves encontradas para que a documentação seja gerada de novo. Alguns exemplos:

| Nome antigo | Nome atual |
| --- | --- |
| `VersionControl` | `versionControl` |
| `routes-md`, `routes-source-viewer`, `routes-html`, ... | `routesMd`, `routesSourceViewer`, `routesHtml`, ... |
| `menus-header`, `menus-header-md`, ... | `menusHeader`, `menusHeaderMd`, ... |
| `path-click` (em menus) | `pathClick` |
| `PathConfig`, `UpdateDate`, `PreviewProject` (em versões) | `path`, `updateDate`, `previewProject` |
| `source-viewer`, `source-viewer-path` | `sourceViewer`, `sourceViewerPath` |
| `site.ThemeDefault`, `site.ThemeModeDefault`, `site.FocusMode` | `site.defaultTheme`, `site.defaultThemeMode`, `site.focusMode.enabled` |
| `site.layoutsConfigPathOficial` | `site.layoutsConfigPathOfficial` |
| qualquer chave de `site` que comece com maiúscula (os antigos `Icon*`) | `site.icons` |
| um nome em `site.icons` que comece com maiúscula | o mesmo nome com inicial minúscula |

`gitpagedocs doctor` aponta as primeiras chaves antigas de uma pasta. Rodar `gitpagedocs` de novo reescreve a configuração no formato atual (veja [O que uma nova escrita preserva](#o-que-uma-nova-escrita-preserva)).

## Idiomas: `site.languages` e `langs/`

Os textos da interface não ficam no `config.json`. Eles ficam num arquivo por idioma, e `site.languages` registra os idiomas, na ordem do menu, ligando (`true`) ou desligando (`false`) cada um:

```json
{ "site": { "languages": { "en": true, "pt": true, "es": false } } }
```

Cada idioma pode também indicar o seu arquivo, com a forma `{ "enabled": true, "path": "..." }`. Sem caminho, o arquivo é `langs/<idioma>.json`. Um arquivo de idioma pode terminar em `.json`, `.js`, `.mjs`, `.ts`, `.xml`, `.txt` ou `.ini`, e deve estar dentro do repositório.

Um idioma desligado some do seletor, e os seus textos não são carregados, mesmo que existam páginas nele.

Cada `langs/<idioma>.json` tem duas partes:

- `langmenu`: os textos do cabeçalho, da busca, do visualizador de código, do player de áudio, do chat de IA e da senha da documentação, além do nome de cada idioma para o seletor;
- `translations`: `notFound`, `navigation` e `footer`.

Textos escritos direto em `site.langmenu` e `translations` ainda funcionam, mas os arquivos de `langs/` vencem quando os dois existem. Uma chave que falta é preenchida com o texto padrão da versão atual.

### Comandos de idioma

Os comandos `config languages` e `config language` alteram somente `site.languages` e preservam o resto do arquivo:

```bash
gitpagedocs config languages                     # lista os idiomas registrados
gitpagedocs config language es off               # desliga o espanhol
gitpagedocs config language es on                # liga de novo
gitpagedocs config language es path gitpagedocs/langs/es.json
gitpagedocs config language pt-BR add            # registra um idioma novo no fim do menu
gitpagedocs config language pt-BR remove         # retira do registro; o arquivo fica
```

Esses comandos seguem algumas regras:

- O nome de um idioma tem de 2 a 32 letras, dígitos, `-` ou `_`, como `en`, `pt-BR` ou `Portuguese`.
- O último idioma ligado não pode ser desligado nem removido: um site sempre tem um.
- O idioma de `defaultLanguage` não pode ser removido. Escolha outro padrão antes.
- `add` cria o arquivo do idioma novo a partir do arquivo de um idioma existente, e acrescenta o nome do novo idioma ao `langmenu`. Um arquivo que já existe, ou que é um script, não é sobrescrito.

Para acrescentar um idioma à mão, crie `gitpagedocs/langs/<idioma>.json` e acrescente `"<idioma>": true` a `site.languages`.

## O arquivo gitpagedocsconfig

As pastas padrão de um projeto são `gitpagedocs/` (a documentação) e `gitpagelayouts/` (os layouts locais). Um projeto que usa outros nomes declara isso num arquivo na **raiz do repositório**, chamado `gitpagedocsconfig`:

```json
{ "gitpagedocs": "docs", "gitpagelayouts": "layouts" }
```

Os nomes de arquivo procurados incluem `gitpagedocsconfig.json`, `gitpagedocsconfig.xml`, `gitpagedocsconfig.js` e `gitpagedocsconfig.ts`, nessa ordem.

Este arquivo é diferente do `.gitpagedocsconfig` com ponto, que guarda as configurações do CLI na pasta do usuário (veja *O arquivo .gitpagedocsconfig, chave por chave*).

O CLI cuida dele assim:

- Com as pastas padrão, nenhum arquivo é necessário, e o CLI não cria um.
- Com outra pasta, o CLI cria `gitpagedocsconfig.json`, ou o atualiza quando ele aponta para outras pastas. As outras chaves do arquivo são mantidas.
- A chave `gitpagelayouts` só é escrita quando a pasta de layouts não é a padrão, ou quando o arquivo já a nomeava: nomeá-la faz o site esperar layouts ali.
- Um `gitpagedocsconfig` em XML, JavaScript ou TypeScript pertence ao autor e não é reescrito. Se ele apontar para pastas diferentes das usadas na execução, o comando para e pede que você mude as pastas no arquivo.

Uma pasta precisa estar dentro do projeto. O CLI recusa caminhos fora do projeto, a própria pasta do projeto e nomes com caracteres que não sejam letras, números, `.`, `_` e `-`.

## O que uma nova escrita preserva

Você pode rodar o CLI de novo sobre uma pasta que já tem documentação. Ele lê o que já existe, juntando os arquivos de `extends`, e só muda o que a execução decide.

Se o `config.json` existente não puder ser lido, o comando para, com a mensagem *Fix it, or delete it to have a new one written, then run the command again*. Ele não continua, porque isso apagaria, entre outras coisas, a senha da documentação.

```mermaid
flowchart TD
  A[gitpagedocs ou gitpagedocs ai] --> B{config.json existe?}
  B -- não --> N[Escreve o site completo]
  B -- ilegível --> X[Para e pede para corrigir ou apagar]
  B -- formato anterior --> O[Reescreve no formato atual, mantendo só site.docsAccess]
  B -- formato atual --> K[Mantém o arquivo e muda só o que a execução decide]
  K --> V{A execução escreve versões?}
  V -- sim --> R[Pergunta, faz cópia e substitui as versões afetadas]
  V -- não --> S[Mantém a lista de versões e atualiza só links não alterados]
```

### Configuração do site

Numa configuração no formato atual, tudo o que está no arquivo fica, inclusive os ajustes que você retirou. Só mudam:

- os nomes (`name`, `headerName`, `footerLinkName`) e os links (`projectLink`, `footerLinkUrl`, `rendering`), e apenas quando continuam como uma geração anterior os escreveu: um valor que você editou à mão é mantido;
- a origem dos layouts (`layoutsConfigPathOfficial`, `layoutsConfigPath`, `layoutsConfigPathTemplates`), quando a execução escolhe os layouts, e os endereços dos layouts oficiais (`layoutsConfigPathOfficialUrl`, `layoutsConfigPathTemplatesOfficial`), se você não os mudou;
- os idiomas e `defaultLanguage`, quando a execução escreve a documentação com IA.

Os textos de `langs/`, o ícone e os layouts ficam como estão. Os arquivos que faltam são criados, menos os de uma pasta de layouts que já tem o seu `config.json`.

Uma lista de versões guardada em outro arquivo, que o `config.json` estende, permanece nesse arquivo.

Uma configuração num formato anterior é escrita de novo. Dela só se aproveita `site.docsAccess`, a proteção por senha.

### Site inicial (`gitpagedocs`)

O comando `gitpagedocs` sem subcomando escreve o site inicial, com a documentação de exemplo que acompanha o CLI.

- Se a pasta já mostra uma documentação, as versões dela ficam. Só os links do repositório e os layouts da execução chegam a ela, junto com os arquivos que faltam.
- Versões que o site não consegue mostrar (num formato anterior, ou que nenhuma configuração lista) dão lugar às do exemplo. Uma versão com o mesmo número de uma versão do exemplo é escrita de novo; as outras são removidas.
- As proteções de demonstração das rotas autorizadas só entram no exemplo oficial. Um site gerado com `--owner` e `--repo` fica público.

### Documentação escrita com IA (`gitpagedocs ai` / `document`)

A versão escrita é a do `package.json` do projeto, ou `1.0.0`. Na pasta dessa versão, o CLI escreve:

- um arquivo Markdown por página e por idioma, em `<idioma>/md/<slug>.md`;
- a configuração da versão, com uma rota em `routesMd` e uma entrada em `menusHeaderMd` por página, na ordem das páginas. As outras listas ficam vazias, e `pages` é `[]`.

Os arquivos das páginas são escritos antes da configuração que os lista, que é escrita por último.

Os idiomas e as versões são tratados assim:

- Os idiomas em que as páginas foram escritas ficam ligados, nessa ordem. Os outros idiomas que o CLI conhece ficam registrados, mas desligados, e os idiomas que você registrou ficam como estão.
- O site abre no idioma principal da documentação, a não ser que você tenha escolhido outro idioma em que ela também foi escrita.
- As versões anteriores do projeto que o site ainda consegue mostrar continuam listadas depois da nova, se `config.versionControl` estiver ligado, que é o padrão. Com ele desligado, são removidas.
- Numa entrada de versão reescrita, o que você acrescentou fica. Só `path`, `updateDate` e os links não alterados são atualizados.

Antes de substituir qualquer coisa, a execução calcula o que se perde:

- **versões reescritas**: as que têm o mesmo número da nova;
- **versões removidas**: as que deixam de ser listadas;
- **versões da documentação de exemplo**: dão lugar à do projeto sem pergunta.

Para as duas primeiras, a execução diz o que substitui ou remove e pede confirmação. Onde ninguém pode responder, ela para, a não ser que `config.overwrite` seja `true`:

```bash
gitpagedocs config set config.overwrite true
```

Com `config.backup` ligado, o `config.json` e as pastas das versões substituídas são copiados antes, para uma pasta de cópias com o nome do momento da cópia, como `2026-12-19T17-30-05-123Z`. Só as 5 cópias mais recentes são mantidas; o que mais estiver nessa pasta fica intacto.

Só pastas que estão dentro da pasta de documentação são apagadas. Se a escrita falhar depois da cópia, a mensagem de erro diz onde a cópia está.
