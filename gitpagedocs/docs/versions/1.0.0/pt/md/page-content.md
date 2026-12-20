# Conteúdo das páginas: Markdown, HTML, vídeo, áudio e outros contêineres

Uma página da documentação é um ou mais **contêineres**. Cada contêiner mostra um tipo de conteúdo: um documento Markdown, uma página HTML, um vídeo, uma faixa de áudio, um PDF, um diagrama Mermaid, um programa, uma lista de downloads, uma lista de links, uma capa ou o visualizador de código-fonte. Esta página descreve como declarar cada tipo na configuração de uma versão (`gitpagedocs/docs/versions/<versão>/config.json`) e os recursos comuns a todos eles: blocos ordenados, paginação, botão de voltar ao topo e marcadores.

A estrutura geral da pasta e as chaves de `config.json` estão em "A pasta gitpagedocs/: config.json, idiomas, versões e páginas". Rotas autorizadas e parâmetros de URL estão em "O visualizador do site: busca, navegação, idiomas e senha".

## Como uma página é montada

Cada tipo de conteúdo tem uma **coleção de rotas** na configuração da versão. Uma rota tem um `id` inteiro, um título e uma descrição por idioma e, conforme o tipo, o arquivo a mostrar em cada idioma. Uma entrada de menu aponta para a rota com `"pathClick": "page:<id>"`.

| Coleção | Contêiner | Chave em `hierarchyPage` |
| --- | --- | --- |
| `routesMd` | Markdown | `md` |
| `routesHtml` | HTML | `html` |
| `routesVideo` | Vídeo | `video` |
| `routesAudio` | Áudio | `audio` |
| `routesPdf` | PDF | `pdf` |
| `routesMmd` | Diagrama Mermaid | `mmd` |
| `routesCode` | Código | `code` |
| `routesDownloads` | Downloads | `downloads` |
| `routesLinks` | Links | `links` |
| `routesHome` | Capa | `home` |
| `routesSourceViewer` | Visualizador de código-fonte | `sourceViewer` |

Rotas de tipos diferentes que compartilham o mesmo `id` aparecem na **mesma página**. A ordem dos contêineres nessa página vem de `hierarchyPage`, escrito em qualquer rota da página ou, para todas as páginas, na configuração da versão; a ordem das seções do menu vem de `hierarchyMenu`:

```json
{ "id": 5, "hierarchyPage": { "video": 0, "md": 1, "sourceViewer": 2, "html": 3, "audio": 4 } }
```

É assim que a página *Introduction to Git* (`id=5`) mostra um vídeo acima do Markdown: a versão tem uma entrada de `routesVideo` com `"id": 5`, sem menu próprio.

```mermaid
flowchart LR
  M["menusHeader*<br/>pathClick: page:id"] --> P["Página com o id"]
  R["routesMd / routesHtml / routesVideo /<br/>routesAudio / routesPdf / routesMmd /<br/>routesCode / routesDownloads /<br/>routesLinks / routesHome / routesSourceViewer"] --> P
  H["hierarchyPage"] -->|ordem dos contêineres| P
  B["pages[].blocks"] -->|ordem explícita| P
  P --> C1["Contêiner Markdown"]
  P --> C2["Contêiner HTML"]
  P --> C3["Contêiner de mídia, PDF, Mermaid, código..."]
  S["site.containerPagination<br/>site.containerBackToTop<br/>site.markdownMarkers"] --> C1
  S --> C2
  S --> C3
```

### Título e descrição de cada rota

Toda rota de conteúdo, menos a capa e o visualizador de código, aceita `layout.title` e `layout.description`, cada um com `placement` (`outside` ou `inside` do contêiner) e `position` (`before` ou `after` do conteúdo):

```json
{ "id": 23, "layout": { "title": { "placement": "outside", "position": "before" }, "description": { "placement": "inside", "position": "after" } } }
```

- No Markdown, o título e a descrição configurados ficam sempre fora do documento renderizado; a posição antes/depois é respeitada. Os títulos escritos dentro do Markdown continuam sendo do documento.
- HTML, vídeo, áudio, PDF, Mermaid, código, downloads e links aceitam as duas posições.
- `titleIsVisible`, `descriptionIsVisible`, alinhamento e estilos continuam valendo. Sem `layout`, a apresentação não muda.
- Valores compartilhados podem ficar em `routeDefaults`; um `layout` explícito na rota substitui o objeto inteiro de `routeDefaults`.

## Markdown

As rotas de `routesMd` indicam um arquivo `.md` por idioma em `path`:

```json
{ "id": 6, "path": { "en": "gitpagedocs/docs/versions/0.0.22/en/md/authorized-routes.md", "pt": "gitpagedocs/docs/versions/0.0.22/pt/md/authorized-routes.md", "es": "gitpagedocs/docs/versions/0.0.22/es/md/authorized-routes.md" } }
```

O que o contêiner Markdown oferece:

- **GitHub-flavored Markdown**: tabelas, listas de tarefas, tachado e links automáticos. O HTML renderizado é sanitizado antes de ser exibido: scripts, esquemas de link inseguros e atributos executáveis são removidos. Tabelas e blocos de código rolam dentro de contêineres estreitos.
- **Realce de sintaxe**: blocos cercados com uma linguagem suportada, como `json`, usam Shiki, com cores que acompanham o tema ativo. Blocos sem linguagem, com linguagem não suportada ou muito grandes ficam em texto simples.
- **Diagramas**: blocos cercados marcados `mermaid` (ou `mmd`) viram diagramas; veja [Mermaid](#diagramas-mermaid).
- **Copiar e baixar**: ao lado do botão de tela cheia, um botão copia o texto `.md` original e outro o baixa como `<arquivo>.md`, no idioma que está sendo lido. Os rótulos vêm de `gitpagedocs/langs/<lang>.json`: `mdCopyLabel`, `mdCopiedLabel`, `mdCopyErrorLabel`, `mdDownloadLabel`.
- **Tela cheia**: `?mdfull=<lang>&file=<caminho do .md>`, por exemplo `?mdfull=en&file=gitpagedocs/docs/versions/0.0.22/en/md/getting-started.md`.
- **Âncoras**: `#id-do-título` rola até um título. A âncora é o título em minúsculas, sem pontuação e com espaços trocados por `-` (`#prerequisites` para `## Prerequisites`).
- **Contraste**: texto, links, texto atenuado e código inline mantêm contraste de pelo menos 4.5:1 nos 254 temas.

Markdown não incorpora vídeos: um vídeo só é tocado por um contêiner de vídeo.

### O guia do documento

O guia é o índice do Markdown atual, configurado na própria rota de `routesMd`:

```json
{ "id": 43, "routeGuideBrand": true, "routeGuideTags": ["h1", "h2", "h3"], "routeGuideSpecificBrand": [], "routeGuideBrandPosition": "left", "routeGuideBrandContainerTop": false }
```

| Chave | Efeito |
| --- | --- |
| `routeGuideBrand` | `true` liga as entradas automáticas; `false` as desliga, sem remover os marcadores explícitos |
| `routeGuideTags` | Tipos de elemento HTML que viram entradas. Omitida, vale `h1` a `h6`; `[]` desliga a indexação automática |
| `routeGuideSpecificBrand` | Filtra as entradas elegíveis pelo ID do elemento; lista vazia não restringe |
| `routeGuideBrandPosition` | Onde o guia fica em relação ao documento: `left`, `center` ou `right` |
| `routeGuideBrandAlignment` | Alinhamento das entradas dentro do guia: `left`, `center` ou `right` |
| `routeGuideBrandContainerTop` | `true` põe o guia acima do documento; `false` permite o guia ao lado em telas largas |

`routeGuideTags` aceita apenas tags seguras do sanitizador, como `p`, `li`, `blockquote`, `pre`, `table` e `img`. As tags são aparadas, comparadas sem diferenciar maiúsculas e deduplicadas; tags não suportadas são ignoradas e informadas no console. O rótulo de uma entrada vem de `title`, depois `alt`, depois do texto visível, limitado a 96 caracteres.

## Marcadores

Um **marcador** realça uma frase ou um elemento HTML dentro do Markdown renderizado e acrescenta uma entrada clicável ao índice; clicar nela rola até o alvo. Os marcadores ficam em `routesMd[].markdownMarkers` e continuam disponíveis com `routeGuideTags: []` ou `routeGuideBrand: false`. Ativação e cores comuns ficam em `site.markdownMarkers`, em `gitpagedocs/config.json`.

```json
{ "id": 51, "markdownMarkers": { "enabled": true, "items": [
  { "id": "reading-target", "text": { "en": "This highlighted sentence is a navigation target.", "pt": "Esta frase realçada é um destino de navegação." }, "label": { "en": "Important detail", "pt": "Detalhe importante" } },
  { "id": "second-cell", "selector": "td", "occurrence": 2, "label": { "en": "Second table cell", "pt": "Segunda célula da tabela" }, "style": { "outlineColor": "var(--secondary)" } }
] } }
```

| Campo | Comportamento |
| --- | --- |
| `id` | Obrigatório, não vazio e único na lista da rota |
| `text` | Frase exata, sensível a maiúsculas, no texto visível; pode atravessar formatação inline |
| `selector` | Seletor CSS de um elemento desse Markdown, como `blockquote`, `td` ou `#exemplo` |
| `occurrence` | Qual ocorrência usar, contando de `1`; padrão: a primeira |
| `label` | Texto do índice; sem ele, vale o `id` |
| `style` | Cores CSS opcionais `background`, `color` e `outlineColor` |

- Informe exatamente um entre `text` e `selector`. Textos, seletores e rótulos aceitam uma string ou um mapa de idiomas (o idioma atual primeiro, depois o inglês).
- O `enabled` da rota vence o do site; `enabled: false` em um item ignora só aquele marcador.
- Estilos se combinam na ordem: site, rota, marcador. Variáveis como `var(--primary)`, `var(--secondary)` e `var(--text)` seguem o tema claro ou escuro.
- Seletores inválidos, IDs duplicados, ocorrências inválidas e alvos ausentes são informados no console e não criam links sem destino.

## HTML

As rotas de `routesHtml` mostram uma página HTML em um iframe. O scaffold inclui o exemplo localizado do DOOM (rota 29, arquivos `doom.html` em cada idioma). A tela cheia de uma rota HTML abre com `?htmlfull=<lang>&file=<caminho>`.

- As páginas HTML inline de um **repositório visitado** rodam isoladas do site, sem o armazenamento dele nem a sessão do leitor.
- As páginas HTML do repositório a partir do qual o site foi construído são do próprio site e não são isoladas; elas são lidas no commit em que o site foi construído.
- Para demonstrações HTML locais em telas estreitas, inclua a meta tag de viewport, use larguras relativas e evite larguras mínimas fixas maiores que o iframe.
- URLs HTML externas mantêm o comportamento de fallback da rota.

## Vídeo

As rotas de `routesVideo` definem `video.videoType` (`youtube`, `vimeo`, `mp4`, …) e `video.pathVideo` por idioma. Para YouTube, `pathVideo` é o id do vídeo. `menusHeaderVideo` põe a rota no menu.

```json
{
  "routesVideo": [
    { "id": 11, "title": { "en": "A brief introduction to Git for beginners | GitHub" }, "fullscreenEnabled": true,
      "video": { "videoType": { "en": "youtube", "pt": "youtube", "es": "youtube" }, "pathVideo": { "en": "r8jQ9hVA2qs", "pt": "r8jQ9hVA2qs", "es": "r8jQ9hVA2qs" } } }
  ],
  "menusHeaderVideo": [
    { "id": 11, "en": { "title": "A brief introduction to Git for beginner...", "pathClick": "page:11" } }
  ]
}
```

- Tela cheia: `?videofull=<lang>&id=<id da rota>` ou `?videofull=<lang>&slug=<id do vídeo>`.
- `"muted": true` dentro de `video` faz o vídeo começar sem som (YouTube `mute=1`, Vimeo `muted=1`, nativo `muted`) e o deixa fora da regra de reprodução exclusiva, para que rode enquanto o rádio ou um áudio explica a imagem.
- Uma rota pode ter `authorization`: as rotas `id=8` a `id=10` do exemplo oficial exigem login (`requireExternalAuth`) e ficam fora do menu até o visitante entrar; a rota `id=11`, sem `authorization`, fica sempre visível.

## Áudio

As rotas de `routesAudio` mostram uma faixa de áudio em seu próprio contêiner; no scaffold, a rota `id=12`. A tela cheia abre com `?audiofull=<lang>&id=12` ou `?audiofull=<lang>&slug=<slug>`.

Um áudio inline legado associado a uma rota Markdown não vira um bloco extra em [blocos ordenados](#blocos-de-conteúdo-ordenados): referencie a rota de áudio explicitamente. Vídeo e áudio voltam ao inglês quando falta o arquivo do idioma selecionado.

### Arquivos de mídia locais

Na execução e no build do Next.js, os PDFs e os arquivos nativos de áudio e vídeo suportados que estão dentro de `gitpagedocs/`, e tudo o que está em pastas `downloads` e `home`, são copiados para os recursos públicos, respeitando o subcaminho do Pages. Arquivos fora dessa pasta precisam já estar em `frontend/public/` ou disponíveis por HTTP(S). Rotas de um repositório remoto resolvem a mídia nativa pelo endereço raw do repositório.

### Reprodução exclusiva

Com `site.mediaExclusivePlayback` (padrão `true` em `gitpagedocs/config.json`), só um som toca por vez:

| Começa a tocar | É pausado |
| --- | --- |
| um vídeo de rota | o rádio do cabeçalho e as faixas de áudio; a narração para |
| o rádio do cabeçalho | vídeos de rota e faixas de áudio; a narração para |
| uma faixa de áudio | vídeos de rota e o rádio do cabeçalho; a narração para |
| a narração nativa | vídeos de rota, o rádio e as faixas de áudio |

| Origem (`video.videoType`) | Detecta o play | Pausa |
| --- | --- | --- |
| `youtube` | API IFrame Player do YouTube (`enablejsapi=1`, estado `PLAYING`) | `pauseVideo()` |
| `vimeo` | protocolo `postMessage` do player Vimeo (evento `play`) | método `pause` |
| `mp4`, `webm`, `ogg`, … (nativo) | evento `play` do elemento | `pause()` |
| outro embed (`tiktok`, `instagram`, …) | foco entrando no player | recarrega o embed |

`"mediaExclusivePlayback": false` em `site` deixa os players livres; o rádio e as faixas de áudio continuam pausando um ao outro.

## PDF

As rotas de `routesPdf` indicam `pdf.pathPdf` por idioma; `menusHeaderPdf` usa `page:23` no exemplo incluído. As opções de pré-visualização, download e nova aba da rota ficam dentro de `pdf`:

```json
{ "id": 23, "pdf": { "pathPdf": { "en": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf", "pt": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf", "es": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf" }, "previewEnabled": true, "downloadEnabled": true, "openInNewTabEnabled": true } }
```

- `site.pdf` aceita `enabled`, `previewEnabled`, `downloadEnabled` e `openInNewTabEnabled`, todos com padrão `true`.
- Em telas estreitas e de toque, o site desenha as páginas do PDF na largura do contêiner. Nos demais casos, e em novas abas, o visualizador nativo do navegador mostra o PDF por URLs Blob `application/pdf` validadas.
- Pré-visualização, download e nova aba exigem permissão CORS para arquivos externos. Abrir em nova aba não navega até a URL raw do repositório.
- Com a pré-visualização desligada, a primeira ação de download ou nova aba carrega o PDF; os bytes ficam em cache. Erros de arquivo, de rede e pop-ups bloqueados são informados, sem cair silenciosamente na URL raw.
- Os ícones das ações são independentes: `site.icons.pdfDownload` (padrão `LuDownload`) e `site.icons.pdfOpenInNewTab` (padrão `LuExternalLink`).
- O CLI inclui o PDF real do guia do projeto em cada versão gerada, em `en/pdfs/gitpagedocs-project-guide.pdf`; a rota de exemplo aponta os três idiomas para ele.

## Diagramas Mermaid

Mermaid tem duas formas no site.

**Dentro de um Markdown**, um bloco cercado marcado `mermaid` ou `mmd` é desenhado como diagrama nas páginas, no modo foco e nas prévias do visualizador de código, com as cores do tema e sem ultrapassar a largura da página. O código continua disponível abaixo do diagrama, e copiar/baixar preserva a fonte original.

```mermaid
flowchart LR
  A[Escrever a página] --> B{Precisa de diagrama?}
  B -- sim --> C[Adicionar um bloco mermaid]
  B -- não --> D[Publicar]
  C --> D
```

Use `accTitle` e `accDescr` para diagramas acessíveis. A segurança estrita desliga ações de clique e callbacks; os limites são 50.000 caracteres de fonte e 500 arestas. Diagramas inválidos, grandes demais ou com falha ficam legíveis como código.

**Como contêiner próprio**, uma rota de `routesMmd` abre o diagrama com mover, ampliar, ler a fonte, copiar e baixar como `.mmd` ou SVG:

```json
{
  "routesMmd": [
    { "id": 70, "title": { "en": "Publishing flow" }, "path": { "en": "gitpagedocs/docs/versions/<version>/en/mmd/mermaid.mmd" } },
    { "id": 71, "title": { "en": "Checkout scenarios" }, "path": { "en": "gitpagedocs/docs/versions/<version>/en/mmd/mermaid-config.json" } }
  ],
  "menusHeaderMmd": [
    { "id": 70, "en": { "title": "Publishing flow", "pathClick": "page:70" } },
    { "id": 71, "en": { "title": "Checkout scenarios", "pathClick": "page:71" } }
  ],
  "hierarchyPage": { "md": 0, "sourceViewer": 1, "html": 2, "video": 3, "audio": 4, "pdf": 5, "mmd": 6 }
}
```

| Arquivo em `path` | Resultado |
| --- | --- |
| `.mmd` ou `.mermaid` | Só o diagrama, com qualquer tipo de diagrama Mermaid |
| `.json` | Uma configuração de cenários |
| `.js`, `.mjs` ou `.ts` | A mesma configuração como literal de `export default` (lido como dado, nunca executado) |
| `.txt` ou `.ini` | A mesma configuração em linhas `chave = valor` |

### Cenários

Cenários são percursos nomeados pelo diagrama, reproduzidos passo a passo com reproduzir, pausar, avançar, reiniciar e velocidade:

```json
{ "title": "Checkout flow", "diagram": "mermaid-checkout.mmd",
  "playback": { "stepDurationMs": 1600, "speeds": [0.5, 1, 1.5, 2], "defaultSpeed": 1, "autoPlay": false, "loop": false },
  "scenarios": [ { "id": "declined", "title": "Payment declined", "outcome": "failure", "steps": [
    { "title": "Cart", "nodes": ["cart"], "status": "active" },
    { "title": "Payment", "nodes": ["payment"], "edges": ["stock->payment"], "status": "active" },
    { "title": "Declined", "nodes": ["declined"], "edges": ["approved->declined"], "status": "failure", "durationMs": 2400 } ] } ],
  "details": { "payment": "The card goes to the payment provider.", "stock": { "title": "Stock check", "text": "Every item is reserved for ten minutes." } } }
```

| Chave | Significado |
| --- | --- |
| `diagram` / `source` | Um `.mmd` na pasta da configuração (ou subpasta), ou o texto do diagrama na própria configuração |
| `playback.stepDurationMs` | Tempo de cada passo na velocidade 1 (100 a 60000); padrão 1600 |
| `playback.speeds`, `playback.defaultSpeed` | Velocidades oferecidas (0,1 a 8) e a inicial |
| `playback.autoPlay`, `playback.loop` | Começar ao abrir; recomeçar após o último passo |
| `scenarios[].outcome` | `success`, `failure` ou `neutral`; sucesso e falha mostram um selo |
| `steps[].nodes` / `steps[].edges` | Ids de nós e conexões `origem->destino`, como escritos no diagrama |
| `steps[].selectors` | Seletores CSS no diagrama desenhado, para tipos sem ids de nó |
| `steps[].status` | `active` (padrão), `success`, `failure` ou `warning` |
| `details.<id do nó>` | Texto, ou `title` e `text`, aberto por uma interrogação no canto do nó (até 5000 caracteres) |

Com `"editable": true` na rota, o leitor edita o diagrama na página (forma em formulário ou arrastando blocos, com desfazer/refazer); copiar e baixar usam a versão editada, e nada é gravado no site. O diagrama aceita zoom de 25% a 800%, Ctrl + rolagem (⌘ no macOS), setas para mover, `+`/`-` para ampliar e `0` para ver tudo.

## Código

Uma rota de `routesCode` abre um pequeno ambiente de desenvolvimento: o programa com cores e números de linha, a entrada, a saída, um botão Executar e um depurador passo a passo. Linguagens conhecidas: Java, Rust, Python, C#, C++, TypeScript, JavaScript, Go e C. `?only=code` abre o contêiner sozinho.

```json
{
  "hierarchyPage": { "md": 0, "sourceViewer": 1, "html": 2, "video": 3, "audio": 4, "pdf": 5, "mmd": 6, "code": 7 },
  "routesCode": [
    { "id": 82, "path": { "en": "docs/en/code-sum-python.json", "pt": "docs/pt/code-sum-python.json" },
      "title": { "en": "Sum from 1 to n in Python", "pt": "Soma de 1 a n em Python" }, "titleIsVisible": true,
      "editable": true, "runner": { "url": "https://run.example.com/api/v2/execute", "timeoutMs": 10000 } }
  ],
  "menusHeaderCode": [
    { "id": 82, "en": { "title": "Sum in Python", "pathClick": "page:82" }, "pt": { "title": "Soma em Python", "pathClick": "page:82" } }
  ]
}
```

| Chave da rota | O que faz |
| --- | --- |
| `path` | Arquivo-fonte (`.java`, `.rs`, `.py`, `.cs`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.ts`, `.js`, `.mjs`, `.go`, `.c`, `.h`) ou configuração (`.json`, `.xml`, `.config.js`, `.config.mjs`, `.config.ts`, `.txt`, `.ini`) |
| `editable` | `true` deixa o leitor alterar o programa, a entrada e a saída esperada; nada é salvo |
| `runner.url` | Serviço que executa os programas (HTTPS, ou HTTP em `localhost`) |
| `runner.timeoutMs` | Tempo máximo de uma execução, de 1000 a 60000 (padrão 10000) |

O arquivo de configuração acrescenta entrada, saída esperada e passos:

```json
{ "title": "Sum from 1 to n in Python", "file": "code-sum.py", "input": "3\n", "output": "6\n",
  "debug": { "breakpoints": [5], "stepDurationMs": 1200, "steps": [
    { "line": 1, "variables": {}, "note": "The program reads the number n from its input." },
    { "line": 5, "variables": { "n": 3, "total": 6 }, "output": "6\n", "note": "The total is printed." } ] } }
```

- `file` indica o arquivo-fonte (a extensão define a linguagem); `source` e `language` escrevem o programa dentro da configuração.
- `debug.steps` tem uma entrada por parada: `line`, `variables`, `stack`, `output` e `note`. `debug.breakpoints` são as linhas de parada iniciais.
- JavaScript roda no navegador, em um worker encerrado após o tempo permitido, com `input`, `readLine()` e um `console` que imprime no painel Saída. As demais linguagens, e também o JavaScript quando há `runner.url`, rodam no serviço de `runner.url`, que recebe e responde no formato do motor de execução Piston:

```json
{ "language": "python", "version": "*", "files": [{ "name": "code-sum.py", "content": "print(6)" }], "stdin": "3\n" }
```

Sem serviço, essas linguagens mostram o programa, a saída esperada e os passos. A página `/code-studio`, que só existe no modo de busca do visualizador, monta um exemplo do zero e baixa a configuração (`code-<linguagem>.json`) para salvar em `gitpagedocs/docs/versions/<versão>/<idioma>/code/`.

## Downloads

Uma rota de `routesDownloads` mostra uma lista de arquivos, cada um com seu botão:

```json
{
  "hierarchyPage": { "md": 0, "sourceViewer": 1, "html": 2, "video": 3, "audio": 4, "pdf": 5, "mmd": 6, "code": 7, "downloads": 8 },
  "routesDownloads": [
    { "id": 90, "path": { "en": "docs/en/downloads/downloads.json", "pt": "docs/pt/downloads/downloads.json" }, "title": { "en": "Files to download", "pt": "Arquivos para baixar" }, "titleIsVisible": true }
  ],
  "menusHeaderDownloads": [
    { "id": 90, "en": { "title": "Downloads", "pathClick": "page:90" }, "pt": { "title": "Downloads", "pathClick": "page:90" } }
  ]
}
```

O arquivo indicado em `path` descreve as colunas, o botão comum e os itens; um item pode trazer o próprio `button`:

```json
{ "title": "Files to download", "description": "Everything you need to start.", "columns": 2,
  "button": { "label": "Download", "icon": "FiDownload", "iconVisible": true, "width": "full" },
  "items": [
    { "title": "First steps", "description": "A short text.", "size": "1 KB", "file": "getting-started.txt" },
    { "title": "Starter kit", "file": "files/starter-kit.zip", "fileName": "my-kit.zip",
      "button": { "label": "Download the kit", "icon": "FiPackage", "lightCss": "background: #0f766e;", "darkCss": "background: #14b8a6;" } },
    { "title": "Picture", "file": "logo.png" },
    { "title": "From another site", "url": "https://example.com/files/manual.rar" } ] }
```

Um item usa `file` (arquivo local, com `fileName` opcional para o nome salvo) ou `url` (arquivo em outro site). A mesma configuração pode ser escrita em XML (`<downloads columns="2">` com elementos `<button>` e `<item>`), em módulo `.config.js`, `.config.mjs` ou `.config.ts` com `export default`, ou em `.txt`/`.ini`.

## Links

Uma rota de `routesLinks` mostra uma lista de links. A configuração indica o título, onde os links abrem (`target`), o rótulo do botão e os itens com `title` e `url`:

```ini
title = Useful links
target = newTab
items = [{"title":"Repository","url":"https://github.com/me/project"},{"title":"Site","url":"https://example.com"}]

[button]
label = Open
```

## Capa

Uma rota de `routesHome` mostra uma capa: título, subtítulo, um comando, botões de ação que levam a uma rota e a margem lateral:

```json
{ "title": "My project", "subtitle": "What it does", "command": "npm install my-project", "actions": [{ "label": "Open the guide", "route": 1 }], "sideMargin": { "min": 24, "max": 112, "fluid": 6 } }
```

Uma capa com `pagination.items` mostra várias capas, uma por vez; sem isso, é uma capa só.

## Visualizador de código-fonte

Um visualizador no estilo do GitHub pode aparecer dentro da documentação por meio de `routesSourceViewer` e `menusHeaderSourceViewer`. Cada rota usa `sourceViewer: true` e `sourceViewerPath`:

```json
{ "id": 7, "sourceViewer": true, "sourceViewerPath": "https://github.com/Vidigal-code/git-page-docs/tree/main" }
```

No scaffold, é a rota `id=7`. No modo de busca, o visualizador também existe como rota própria do site, `/source-viewer/<owner>/<repo>/tree/<branch>/<caminho>`, com um botão de voltar (chave `sourceViewerBackLabel` do `langmenu`) que retorna à raiz do site mantendo o tema. As prévias de Markdown dentro dele desenham diagramas Mermaid.

## Configuração em texto e em vários arquivos

Os contêineres de links, downloads, capa, código e Mermaid aceitam a mesma configuração em três formas:

- **`.txt`**: um `chave = valor` por linha. Um ponto no nome põe uma chave dentro de outra, `#` e `;` começam um comentário, e listas ou objetos são JSON em uma linha.
- **`.ini`**: igual, com seções: as chaves depois de `[nome]` ficam dentro de `nome`.
- **Vários arquivos**: qualquer um deles pode indicar outros em `extends`. Os arquivos são unidos na ordem indicada, as listas uma depois da outra, e as chaves da própria configuração entram por último. Um caminho dentro de um arquivo unido parte da pasta da configuração indicada pela rota.

```text
code.txt
```

```txt
# The program, what it reads and the steps of the debugger.
title = Sum
file = sum.py
input = "3\n"
output = "6\n"
debug.stepDurationMs = 800
debug.breakpoints = [3]
debug.steps = [{"line":1,"note":"Reads n."},{"line":3,"variables":{"n":3},"output":"6\n"}]
```

O mesmo resultado com `extends`:

```json
{ "extends": "debug/steps.ini", "title": "Sum", "file": "sum.py", "input": "3\n", "output": "6\n" }
```

```ini
[debug]
stepDurationMs = 800
breakpoints = [3]
steps = [{"line":1,"note":"Reads n."},{"line":3,"variables":{"n":3},"output":"6\n"}]
```

## Blocos de conteúdo ordenados

Quando uma página precisa de vários contêineres em uma ordem própria, inclusive repetidos, use o array `pages` no nível principal da configuração da versão. Cada bloco referencia uma rota já definida; a página tem uma única URL e os blocos não criam destinos de menu separados.

```json
{ "pages": [ { "id": 39, "blocks": [ { "id": "intro", "type": "md", "routeId": 1 }, { "id": "repeat", "type": "md", "routeId": 1 } ] } ] }
```

Depois, crie uma entrada de menu com `"pathClick": "page:39"` em cada idioma.

- `pages[].id` é um inteiro que não pode coincidir com o id de uma rota existente; se coincidir, a página é ignorada e a rota é preservada.
- `blocks[].id` é uma string não vazia, única na página. Dois blocos podem usar o mesmo `routeId`.
- `type` é exatamente `md`, `html`, `video`, `audio`, `pdf`, `mmd`, `code`, `downloads`, `home` ou `links`; `routeId` escolhe uma rota da coleção desse tipo.
- A ordem do array é a ordem de exibição, independente de `hierarchyPage`.
- Cada bloco usa as opções da sua rota (origem, tradução, dimensões, ações de PDF, controles de mídia, autorização). Para opções diferentes no mesmo arquivo, defina duas rotas com o mesmo caminho e ids diferentes.
- O `pages` da versão substitui o array raiz; `[]` limpa a lista. Definições inválidas e referências inexistentes são ignoradas sem impedir as outras páginas; ids duplicados preservam a primeira entrada válida.
- O modo foco e a narração leem os blocos Markdown autorizados na ordem do array. Copiar/baixar no foco junta as fontes com duas quebras de linha e usa `page-39.md`. Cada contêiner Markdown visível mantém suas próprias ações. IDs de títulos ganham um prefixo por bloco para evitar âncoras duplicadas.
- O `authorization` da página protege o destino composto, e cada rota mantém suas próprias exigências. Markdown e PDF não inventam tradução quando falta o arquivo do idioma.

A página 39 do scaffold reúne três blocos Markdown, dois HTML, dois vídeos, dois áudios e três PDFs (rotas 1, 2, 30, 29, 11, 12 e 23), no menu Guias → Leia e explore → Múltiplos blocos de conteúdo.

## Containers paginados

A paginação mostra vários arquivos em **um único contêiner**, de qualquer tipo (Markdown, HTML, vídeo, áudio, PDF, Mermaid, código, downloads, links ou capa). Cadastre os arquivos na coleção correspondente e liste os ids, em ordem, em `pagination.items` na rota do contêiner:

```json
{ "id": 51,
  "path": { "en": "gitpagedocs/docs/versions/<version>/en/md/pagination-first.md", "pt": "gitpagedocs/docs/versions/<version>/pt/md/pagination-first.md", "es": "gitpagedocs/docs/versions/<version>/es/md/pagination-first.md" },
  "pagination": { "items": [
    { "routeId": 51, "title": { "en": "First lesson", "pt": "Primeira lição", "es": "Primera lección" } },
    { "routeId": 1, "title": { "en": "Getting started", "pt": "Primeiros passos", "es": "Primeros pasos" }, "description": { "en": "Configure your project", "pt": "Configure seu projeto", "es": "Configura tu proyecto" } } ] } }
```

Os padrões do site ficam em `site.containerPagination`, em `gitpagedocs/config.json`: os quatro controles (primeira, anterior, próxima, última) ativos, abaixo do conteúdo, à direita, com ícones e contador atual/total.

| Opção | Valores e comportamento |
| --- | --- |
| `enabled` | Liga ou desliga; a rota vence o padrão do site |
| `alignment` | `left`, `center`, `right`; padrão `right` |
| `placement` | `top`, `bottom`, `both`; padrão `bottom` |
| `display` | `icon` ou `text`; padrão `icon` |
| `showCount` | Mostra item atual e total; padrão `true` |
| `controls` | Liga individualmente `first`, `previous`, `next`, `last` |
| `icons` / `iconSize` | Tags do React Icons e tamanho CSS; as cores seguem o tema |
| `labels` | Texto ou mapa de idiomas para as ações e `pages` |
| `items` | Lista ordenada com `routeId` inteiro do mesmo tipo de conteúdo |
| `items[].title` / `description` | Mapas de idiomas que substituem os metadados do item |

- Cada contêiner guarda sua própria seleção; trocar de página o mantém no lugar e só o traz de volta à vista quando o início está acima da tela.
- Botões sem destino ficam desabilitados; paginação desligada mostra a rota original. Referências inválidas são informadas no console, fontes sem autorização são excluídas, e a paginação de outra rota não é expandida.
- No modo foco, a paginação Markdown continua disponível e a troca de arquivo volta à primeira seção. Ctrl+K indexa os itens de contêineres com destino no menu. A seleção reinicia ao mudar idioma, versão ou recarregar.
- Trocar de mídia substitui o player anterior, mantendo a reprodução exclusiva.

O exemplo de validação fica em Guias > Leia e explore > Exemplo de containers paginados (página 50).

## Voltar ao topo

Há dois botões diferentes.

**A seta da página** usa `site.backToTop`. Ela aparece nas páginas da documentação e no guia introdutório somente quando a página rola e tem pelo menos `minPageHeightViewports` telas de altura:

```json
{ "site": { "backToTop": { "enabled": true, "minPageHeightViewports": 3 } } }
```

`enabled: false` a esconde; o limite aceita um número finito maior que 1 (senão vale 3). `site.documentNavigation.position` (`left`, `center` ou `right`, padrão `center`) posiciona o grupo Anterior, Próximo e Voltar ao topo no rodapé, sem mudar as regras de visibilidade da seta.

**O botão no fim de um contêiner** usa `site.containerBackToTop` para todos os contêineres, ou `backToTop` na rota de um contêiner. Vem desligado:

```json
{ "id": 55, "pdf": { "pathPdf": { "en": "gitpagedocs/docs/versions/<version>/en/pdfs/reference.pdf" } }, "backToTop": { "enabled": true, "display": "text" } }
```

| Opção | Valores e comportamento |
| --- | --- |
| `enabled` | `true` ou `false`; padrão `false` |
| `minPageHeightViewports` | Altura mínima da página em telas: número finito maior que `1`; padrão `3` |
| `alignment` | `left`, `center` ou `right`; padrão `right`. Ao lado de uma paginação, segue o alinhamento dela |
| `display` | `icon` ou `text`; padrão `icon`. O texto vem da entrada `backToTop` do `langmenu` |
| `icon` / `iconSize` | Tag do React Icons e tamanho CSS; padrões `FiArrowUp` e `20px` |

- Cada opção da rota vence a mesma opção do site; uma opção ausente ou inválida usa a seguinte, até os padrões.
- `backToTop` dentro de `routeDefaults` liga o botão em todas as rotas da versão; uma rota com `backToTop` próprio substitui o de `routeDefaults` por inteiro.
- O botão volta ao topo e leva o foco do teclado para lá, sem animação para quem pediu movimento reduzido. Em um contêiner paginado, fecha a linha dos controles; com `placement: "top"`, continua no fim. Em tela cheia não aparece.
- As chaves são as mesmas em `.json`, `.js`, `.ts`, `.xml`, `.txt` e `.ini`:

```ini
[site.containerBackToTop]
enabled = true
minPageHeightViewports = 4
alignment = center
display = text
```

## Tela cheia

Expandir um vídeo, um áudio ou um HTML preserva o arquivo selecionado e a mesma instância do player ou do iframe. O visualizador pede a tela cheia nativa quando ela existe; Esc ou os controles do navegador fecham e sincronizam a URL. Se a tela cheia não estiver disponível ou for negada, o conteúdo se expande dentro da página, com botão de fechar e Esc. Markdown e PDF mantêm seu comportamento de leitura próprio.
