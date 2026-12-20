# Page content: Markdown, HTML, video, audio and other containers

A documentation page is one or more **containers**. Each container shows one type of content: a Markdown document, an HTML page, a video, an audio track, a PDF, a Mermaid diagram, a program, a list of downloads, a list of links, a cover or the source code viewer. This page describes how to declare each type in a version's configuration (`gitpagedocs/docs/versions/<version>/config.json`) and the features common to all of them: ordered blocks, pagination, the back-to-top button and markers.

The overall folder structure and the `config.json` keys are in "The gitpagedocs/ folder: config.json, languages, versions and pages". Authorized routes and URL parameters are in "The site viewer: search, navigation, languages and password".

## How a page is assembled

Each content type has a **route collection** in the version's configuration. A route has an integer `id`, a title and a description per language and, depending on the type, the file to show in each language. A menu entry points to the route with `"pathClick": "page:<id>"`.

| Collection | Container | Key in `hierarchyPage` |
| --- | --- | --- |
| `routesMd` | Markdown | `md` |
| `routesHtml` | HTML | `html` |
| `routesVideo` | Video | `video` |
| `routesAudio` | Audio | `audio` |
| `routesPdf` | PDF | `pdf` |
| `routesMmd` | Mermaid diagram | `mmd` |
| `routesCode` | Code | `code` |
| `routesDownloads` | Downloads | `downloads` |
| `routesLinks` | Links | `links` |
| `routesHome` | Cover | `home` |
| `routesSourceViewer` | Source code viewer | `sourceViewer` |

Routes of different types that share the same `id` appear on the **same page**. The order of the containers on that page comes from `hierarchyPage`, written in any route of the page or, for all the pages, in the configuration of the version; the order of the menu sections comes from `hierarchyMenu`:

```json
{ "id": 5, "hierarchyPage": { "video": 0, "md": 1, "sourceViewer": 2, "html": 3, "audio": 4 } }
```

This is how the *Introduction to Git* page (`id=5`) shows a video above the Markdown: the version has a `routesVideo` entry with `"id": 5`, without its own menu.

```mermaid
flowchart LR
  M["menusHeader*<br/>pathClick: page:id"] --> P["Page with the id"]
  R["routesMd / routesHtml / routesVideo /<br/>routesAudio / routesPdf / routesMmd /<br/>routesCode / routesDownloads /<br/>routesLinks / routesHome / routesSourceViewer"] --> P
  H["hierarchyPage"] -->|container order| P
  B["pages[].blocks"] -->|explicit order| P
  P --> C1["Markdown container"]
  P --> C2["HTML container"]
  P --> C3["Media, PDF, Mermaid, code container..."]
  S["site.containerPagination<br/>site.containerBackToTop<br/>site.markdownMarkers"] --> C1
  S --> C2
  S --> C3
```

### Title and description of each route

Every content route, except the cover and the source viewer, accepts `layout.title` and `layout.description`, each with `placement` (`outside` or `inside` the container) and `position` (`before` or `after` the content):

```json
{ "id": 23, "layout": { "title": { "placement": "outside", "position": "before" }, "description": { "placement": "inside", "position": "after" } } }
```

- In Markdown, the configured title and description always stay outside the rendered document; the before/after position is respected. Headings written inside the Markdown still belong to the document.
- HTML, video, audio, PDF, Mermaid, code, downloads and links accept both placements.
- `titleIsVisible`, `descriptionIsVisible`, alignment and styles still apply. Without `layout`, the presentation does not change.
- Shared values can go in `routeDefaults`; an explicit `layout` on the route replaces the entire `routeDefaults` object.

## Markdown

`routesMd` routes point to one `.md` file per language in `path`:

```json
{ "id": 6, "path": { "en": "gitpagedocs/docs/versions/0.0.22/en/md/authorized-routes.md", "pt": "gitpagedocs/docs/versions/0.0.22/pt/md/authorized-routes.md", "es": "gitpagedocs/docs/versions/0.0.22/es/md/authorized-routes.md" } }
```

What the Markdown container offers:

- **GitHub-flavored Markdown**: tables, task lists, strikethrough and autolinks. The rendered HTML is sanitized before it is displayed: scripts, unsafe link schemes and executable attributes are removed. Tables and code blocks scroll inside narrow containers.
- **Syntax highlighting**: fenced blocks with a supported language, such as `json`, use Shiki, with colors that follow the active theme. Blocks without a language, with an unsupported language or that are too large stay as plain text.
- **Diagrams**: fenced blocks marked `mermaid` (or `mmd`) become diagrams; see [Mermaid](#mermaid-diagrams).
- **Copy and download**: next to the fullscreen button, one button copies the original `.md` text and another downloads it as `<file>.md`, in the language being read. The labels come from `gitpagedocs/langs/<lang>.json`: `mdCopyLabel`, `mdCopiedLabel`, `mdCopyErrorLabel`, `mdDownloadLabel`.
- **Fullscreen**: `?mdfull=<lang>&file=<path of the .md>`, for example `?mdfull=en&file=gitpagedocs/docs/versions/0.0.22/en/md/getting-started.md`.
- **Anchors**: `#heading-id` scrolls to a heading. The anchor is the heading in lowercase, without punctuation and with spaces replaced by `-` (`#prerequisites` for `## Prerequisites`).
- **Contrast**: text, links, muted text and inline code keep a contrast of at least 4.5:1 across the 254 themes.

Markdown does not embed videos: a video is only played by a video container.

### The document guide

The guide is the table of contents of the current Markdown, configured on the `routesMd` route itself:

```json
{ "id": 43, "routeGuideBrand": true, "routeGuideTags": ["h1", "h2", "h3"], "routeGuideSpecificBrand": [], "routeGuideBrandPosition": "left", "routeGuideBrandContainerTop": false }
```

| Key | Effect |
| --- | --- |
| `routeGuideBrand` | `true` turns on automatic entries; `false` turns them off, without removing explicit markers |
| `routeGuideTags` | HTML element types that become entries. If omitted, `h1` to `h6` apply; `[]` turns off automatic indexing |
| `routeGuideSpecificBrand` | Filters eligible entries by element ID; an empty list does not restrict |
| `routeGuideBrandPosition` | Where the guide sits relative to the document: `left`, `center` or `right` |
| `routeGuideBrandAlignment` | Alignment of the entries inside the guide: `left`, `center` or `right` |
| `routeGuideBrandContainerTop` | `true` puts the guide above the document; `false` allows the guide alongside it on wide screens |

`routeGuideTags` accepts only tags that are safe for the sanitizer, such as `p`, `li`, `blockquote`, `pre`, `table` and `img`. Tags are trimmed, compared case-insensitively and deduplicated; unsupported tags are ignored and reported in the console. An entry's label comes from `title`, then `alt`, then the visible text, limited to 96 characters.

## Markers

A **marker** highlights a phrase or an HTML element inside the rendered Markdown and adds a clickable entry to the table of contents; clicking it scrolls to the target. Markers live in `routesMd[].markdownMarkers` and remain available with `routeGuideTags: []` or `routeGuideBrand: false`. Activation and shared colors live in `site.markdownMarkers`, in `gitpagedocs/config.json`.

```json
{ "id": 51, "markdownMarkers": { "enabled": true, "items": [
  { "id": "reading-target", "text": { "en": "This highlighted sentence is a navigation target.", "pt": "Esta frase realçada é um destino de navegação." }, "label": { "en": "Important detail", "pt": "Detalhe importante" } },
  { "id": "second-cell", "selector": "td", "occurrence": 2, "label": { "en": "Second table cell", "pt": "Segunda célula da tabela" }, "style": { "outlineColor": "var(--secondary)" } }
] } }
```

| Field | Behavior |
| --- | --- |
| `id` | Required, non-empty and unique within the route's list |
| `text` | Exact, case-sensitive phrase in the visible text; may span inline formatting |
| `selector` | CSS selector for an element of this Markdown, such as `blockquote`, `td` or `#example` |
| `occurrence` | Which occurrence to use, counting from `1`; default: the first |
| `label` | Table of contents text; without it, the `id` is used |
| `style` | Optional CSS colors `background`, `color` and `outlineColor` |

- Provide exactly one of `text` and `selector`. Texts, selectors and labels accept a string or a language map (the current language first, then English).
- The route's `enabled` wins over the site's; `enabled: false` on an item ignores only that marker.
- Styles combine in this order: site, route, marker. Variables such as `var(--primary)`, `var(--secondary)` and `var(--text)` follow the light or dark theme.
- Invalid selectors, duplicate IDs, invalid occurrences and missing targets are reported in the console and do not create links without a destination.

## HTML

`routesHtml` routes show an HTML page in an iframe. The scaffold includes the localized DOOM example (route 29, `doom.html` files in each language). The fullscreen view of an HTML route opens with `?htmlfull=<lang>&file=<path>`.

- Inline HTML pages from a **visited repository** run isolated from the site, without its storage or the reader's session.
- HTML pages from the repository the site was built from belong to the site itself and are not isolated; they are read at the commit the site was built from.
- For local HTML demos on narrow screens, include the viewport meta tag, use relative widths and avoid fixed minimum widths larger than the iframe.
- External HTML URLs keep the route's fallback behavior.

## Video

`routesVideo` routes define `video.videoType` (`youtube`, `vimeo`, `mp4`, …) and `video.pathVideo` per language. For YouTube, `pathVideo` is the video id. `menusHeaderVideo` puts the route in the menu.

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

- Fullscreen: `?videofull=<lang>&id=<route id>` or `?videofull=<lang>&slug=<video id>`.
- `"muted": true` inside `video` makes the video start without sound (YouTube `mute=1`, Vimeo `muted=1`, native `muted`) and leaves it out of the exclusive playback rule, so it can play while the radio or an audio track explains the picture.
- A route can have `authorization`: the routes `id=8` to `id=10` of the official example require login (`requireExternalAuth`) and stay out of the menu until the visitor signs in; route `id=11`, without `authorization`, is always visible.

## Audio

`routesAudio` routes show an audio track in its own container; in the scaffold, route `id=12`. Fullscreen opens with `?audiofull=<lang>&id=12` or `?audiofull=<lang>&slug=<slug>`.

A legacy inline audio associated with a Markdown route does not become an extra block in [ordered blocks](#ordered-content-blocks): reference the audio route explicitly. Video and audio fall back to English when the file for the selected language is missing.

### Local media files

When Next.js runs and builds, PDFs and supported native audio and video files inside `gitpagedocs/`, and everything in `downloads` and `home` folders, are copied to the public assets, respecting the Pages subpath. Files outside that folder must already be in `frontend/public/` or available over HTTP(S). Routes from a remote repository resolve native media through the repository's raw address.

### Exclusive playback

With `site.mediaExclusivePlayback` (default `true` in `gitpagedocs/config.json`), only one sound plays at a time:

| Starts playing | Is paused |
| --- | --- |
| a route video | the header radio and audio tracks; narration stops |
| the header radio | route videos and audio tracks; narration stops |
| an audio track | route videos and the header radio; narration stops |
| native narration | route videos, the radio and audio tracks |

| Source (`video.videoType`) | Detects play | Pauses |
| --- | --- | --- |
| `youtube` | YouTube IFrame Player API (`enablejsapi=1`, `PLAYING` state) | `pauseVideo()` |
| `vimeo` | Vimeo player `postMessage` protocol (`play` event) | `pause` method |
| `mp4`, `webm`, `ogg`, … (native) | the element's `play` event | `pause()` |
| other embed (`tiktok`, `instagram`, …) | focus entering the player | reloads the embed |

`"mediaExclusivePlayback": false` in `site` leaves the players free; the radio and audio tracks still pause each other.

## PDF

`routesPdf` routes point to `pdf.pathPdf` per language; `menusHeaderPdf` uses `page:23` in the included example. The route's preview, download and new-tab options live inside `pdf`:

```json
{ "id": 23, "pdf": { "pathPdf": { "en": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf", "pt": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf", "es": "gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf" }, "previewEnabled": true, "downloadEnabled": true, "openInNewTabEnabled": true } }
```

- `site.pdf` accepts `enabled`, `previewEnabled`, `downloadEnabled` and `openInNewTabEnabled`, all defaulting to `true`.
- On narrow and touch screens, the site draws the PDF pages at the container's width. In other cases, and in new tabs, the browser's native viewer shows the PDF through validated `application/pdf` Blob URLs.
- Preview, download and new tab require CORS permission for external files. Opening in a new tab does not navigate to the repository's raw URL.
- With preview turned off, the first download or new-tab action loads the PDF; the bytes are cached. File errors, network errors and blocked pop-ups are reported, without silently falling back to the raw URL.
- The action icons are independent: `site.icons.pdfDownload` (default `LuDownload`) and `site.icons.pdfOpenInNewTab` (default `LuExternalLink`).
- The CLI includes the actual project guide PDF in each generated version, at `en/pdfs/gitpagedocs-project-guide.pdf`; the example route points all three languages to it.

## Mermaid diagrams

Mermaid has two forms on the site.

**Inside a Markdown**, a fenced block marked `mermaid` or `mmd` is drawn as a diagram on pages, in focus mode and in the code viewer previews, with the theme's colors and without exceeding the page width. The code remains available below the diagram, and copy/download preserve the original source.

```mermaid
flowchart LR
  A[Write the page] --> B{Does it need a diagram?}
  B -- yes --> C[Add a mermaid block]
  B -- no --> D[Publish]
  C --> D
```

Use `accTitle` and `accDescr` for accessible diagrams. Strict security disables click actions and callbacks; the limits are 50,000 characters of source and 500 edges. Invalid, oversized or failed diagrams remain readable as code.

**As a container of its own**, a `routesMmd` route opens the diagram with pan, zoom, read the source, copy and download as `.mmd` or SVG:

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

| File in `path` | Result |
| --- | --- |
| `.mmd` or `.mermaid` | The diagram only, with any Mermaid diagram type |
| `.json` | A scenario configuration |
| `.js`, `.mjs` or `.ts` | The same configuration as an `export default` literal (read as data, never executed) |
| `.txt` or `.ini` | The same configuration in `key = value` lines |

### Scenarios

Scenarios are named walkthroughs of the diagram, played step by step with play, pause, step forward, restart and speed:

```json
{ "title": "Checkout flow", "diagram": "mermaid-checkout.mmd",
  "playback": { "stepDurationMs": 1600, "speeds": [0.5, 1, 1.5, 2], "defaultSpeed": 1, "autoPlay": false, "loop": false },
  "scenarios": [ { "id": "declined", "title": "Payment declined", "outcome": "failure", "steps": [
    { "title": "Cart", "nodes": ["cart"], "status": "active" },
    { "title": "Payment", "nodes": ["payment"], "edges": ["stock->payment"], "status": "active" },
    { "title": "Declined", "nodes": ["declined"], "edges": ["approved->declined"], "status": "failure", "durationMs": 2400 } ] } ],
  "details": { "payment": "The card goes to the payment provider.", "stock": { "title": "Stock check", "text": "Every item is reserved for ten minutes." } } }
```

| Key | Meaning |
| --- | --- |
| `diagram` / `source` | A `.mmd` in the configuration's folder (or a subfolder), or the diagram text in the configuration itself |
| `playback.stepDurationMs` | Duration of each step at speed 1 (100 to 60000); default 1600 |
| `playback.speeds`, `playback.defaultSpeed` | Speeds offered (0.1 to 8) and the initial one |
| `playback.autoPlay`, `playback.loop` | Start on open; restart after the last step |
| `scenarios[].outcome` | `success`, `failure` or `neutral`; success and failure show a badge |
| `steps[].nodes` / `steps[].edges` | Node ids and `origem->destino` connections, as written in the diagram |
| `steps[].selectors` | CSS selectors in the drawn diagram, for types without node ids |
| `steps[].status` | `active` (default), `success`, `failure` or `warning` |
| `details.<node id>` | Text, or `title` and `text`, opened by a question mark in the node's corner (up to 5000 characters) |

With `"editable": true` on the route, the reader edits the diagram on the page (in a form or by dragging blocks, with undo/redo); copy and download use the edited version, and nothing is saved to the site. The diagram supports zoom from 25% to 800%, Ctrl + scroll (⌘ on macOS), arrow keys to pan, `+`/`-` to zoom and `0` to fit everything.

## Code

A `routesCode` route opens a small development environment: the program with colors and line numbers, the input, the output, a Run button and a step-by-step debugger. Known languages: Java, Rust, Python, C#, C++, TypeScript, JavaScript, Go and C. `?only=code` opens the container on its own.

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

| Route key | What it does |
| --- | --- |
| `path` | Source file (`.java`, `.rs`, `.py`, `.cs`, `.cpp`, `.cc`, `.cxx`, `.hpp`, `.ts`, `.js`, `.mjs`, `.go`, `.c`, `.h`) or configuration (`.json`, `.xml`, `.config.js`, `.config.mjs`, `.config.ts`, `.txt`, `.ini`) |
| `editable` | `true` lets the reader change the program, the input and the expected output; nothing is saved |
| `runner.url` | Service that runs the programs (HTTPS, or HTTP on `localhost`) |
| `runner.timeoutMs` | Maximum time for one run, from 1000 to 60000 (default 10000) |

The configuration file adds input, expected output and steps:

```json
{ "title": "Sum from 1 to n in Python", "file": "code-sum.py", "input": "3\n", "output": "6\n",
  "debug": { "breakpoints": [5], "stepDurationMs": 1200, "steps": [
    { "line": 1, "variables": {}, "note": "The program reads the number n from its input." },
    { "line": 5, "variables": { "n": 3, "total": 6 }, "output": "6\n", "note": "The total is printed." } ] } }
```

- `file` points to the source file (the extension sets the language); `source` and `language` write the program inside the configuration.
- `debug.steps` has one entry per stop: `line`, `variables`, `stack`, `output` and `note`. `debug.breakpoints` are the initial stop lines.
- JavaScript runs in the browser, in a worker terminated after the allowed time, with `input`, `readLine()` and a `console` that prints to the Output panel. The other languages, and JavaScript too when `runner.url` is set, run on the `runner.url` service, which receives and responds in the format of the Piston execution engine:

```json
{ "language": "python", "version": "*", "files": [{ "name": "code-sum.py", "content": "print(6)" }], "stdin": "3\n" }
```

Without a service, those languages show the program, the expected output and the steps. The `/code-studio` page, which only exists in the viewer's search mode, builds an example from scratch and downloads the configuration (`code-<language>.json`) to save in `gitpagedocs/docs/versions/<version>/<language>/code/`.

## Downloads

A `routesDownloads` route shows a list of files, each with its own button:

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

The file referenced in `path` describes the columns, the shared button and the items; an item can carry its own `button`:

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

An item uses `file` (a local file, with optional `fileName` for the saved name) or `url` (a file on another site). The same configuration can be written in XML (`<downloads columns="2">` with `<button>` and `<item>` elements), as a `.config.js`, `.config.mjs` or `.config.ts` module with `export default`, or in `.txt`/`.ini`.

## Links

A `routesLinks` route shows a list of links. The configuration sets the title, where the links open (`target`), the button label and the items with `title` and `url`:

```ini
title = Useful links
target = newTab
items = [{"title":"Repository","url":"https://github.com/me/project"},{"title":"Site","url":"https://example.com"}]

[button]
label = Open
```

## Cover

A `routesHome` route shows a cover: title, subtitle, a command, action buttons that lead to a route, and the side margin:

```json
{ "title": "My project", "subtitle": "What it does", "command": "npm install my-project", "actions": [{ "label": "Open the guide", "route": 1 }], "sideMargin": { "min": 24, "max": 112, "fluid": 6 } }
```

A cover with `pagination.items` shows several covers, one at a time; without it, it is a single cover.

## Source code viewer

A GitHub-style viewer can appear inside the documentation through `routesSourceViewer` and `menusHeaderSourceViewer`. Each route uses `sourceViewer: true` and `sourceViewerPath`:

```json
{ "id": 7, "sourceViewer": true, "sourceViewerPath": "https://github.com/Vidigal-code/git-page-docs/tree/main" }
```

In the scaffold, it is route `id=7`. In search mode, the viewer also exists as a site route of its own, `/source-viewer/<owner>/<repo>/tree/<branch>/<path>`, with a back button (the `langmenu` key `sourceViewerBackLabel`) that returns to the site root while keeping the theme. Markdown previews inside it draw Mermaid diagrams.

## Configuration in text and in multiple files

The links, downloads, cover, code and Mermaid containers accept the same configuration in three forms:

- **`.txt`**: one `key = value` per line. A dot in the name puts one key inside another, `#` and `;` start a comment, and lists or objects are JSON on a single line.
- **`.ini`**: the same, with sections: the keys after `[nome]` go inside `nome`.
- **Multiple files**: any of them can reference others in `extends`. The files are merged in the order given, lists one after the other, and the configuration's own keys come last. A path inside a merged file is relative to the folder of the configuration referenced by the route.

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

The same result with `extends`:

```json
{ "extends": "debug/steps.ini", "title": "Sum", "file": "sum.py", "input": "3\n", "output": "6\n" }
```

```ini
[debug]
stepDurationMs = 800
breakpoints = [3]
steps = [{"line":1,"note":"Reads n."},{"line":3,"variables":{"n":3},"output":"6\n"}]
```

## Ordered content blocks

When a page needs several containers in its own order, including repeated ones, use the `pages` array at the top level of the version's configuration. Each block references an already defined route; the page has a single URL and the blocks do not create separate menu destinations.

```json
{ "pages": [ { "id": 39, "blocks": [ { "id": "intro", "type": "md", "routeId": 1 }, { "id": "repeat", "type": "md", "routeId": 1 } ] } ] }
```

Then create a menu entry with `"pathClick": "page:39"` in each language.

- `pages[].id` is an integer that cannot match the id of an existing route; if it does, the page is ignored and the route is preserved.
- `blocks[].id` is a non-empty string, unique within the page. Two blocks can use the same `routeId`.
- `type` is exactly `md`, `html`, `video`, `audio`, `pdf`, `mmd`, `code`, `downloads`, `home` or `links`; `routeId` picks a route from that type's collection.
- The array order is the display order, independent of `hierarchyPage`.
- Each block uses its route's options (source, translation, dimensions, PDF actions, media controls, authorization). For different options on the same file, define two routes with the same path and different ids.
- The version's `pages` replaces the root array; `[]` clears the list. Invalid definitions and nonexistent references are ignored without blocking the other pages; duplicate ids keep the first valid entry.
- Focus mode and narration read the authorized Markdown blocks in array order. Copy/download in focus mode joins the sources with two line breaks and uses `page-39.md`. Each visible Markdown container keeps its own actions. Heading IDs get a per-block prefix to avoid duplicate anchors.
- The page's `authorization` protects the composite destination, and each route keeps its own requirements. Markdown and PDF do not invent a translation when the language's file is missing.

Page 39 of the scaffold brings together three Markdown blocks, two HTML, two videos, two audio tracks and three PDFs (routes 1, 2, 30, 29, 11, 12 and 23), in the Guides → Read and explore → Multiple content blocks menu.

## Paginated containers

Pagination shows several files in **a single container**, of any type (Markdown, HTML, video, audio, PDF, Mermaid, code, downloads, links or cover). Register the files in the corresponding collection and list the ids, in order, in `pagination.items` on the container's route:

```json
{ "id": 51,
  "path": { "en": "gitpagedocs/docs/versions/<version>/en/md/pagination-first.md", "pt": "gitpagedocs/docs/versions/<version>/pt/md/pagination-first.md", "es": "gitpagedocs/docs/versions/<version>/es/md/pagination-first.md" },
  "pagination": { "items": [
    { "routeId": 51, "title": { "en": "First lesson", "pt": "Primeira lição", "es": "Primera lección" } },
    { "routeId": 1, "title": { "en": "Getting started", "pt": "Primeiros passos", "es": "Primeros pasos" }, "description": { "en": "Configure your project", "pt": "Configure seu projeto", "es": "Configura tu proyecto" } } ] } }
```

The site defaults live in `site.containerPagination`, in `gitpagedocs/config.json`: all four controls (first, previous, next, last) enabled, below the content, on the right, with icons and a current/total counter.

| Option | Values and behavior |
| --- | --- |
| `enabled` | Turns it on or off; the route wins over the site default |
| `alignment` | `left`, `center`, `right`; default `right` |
| `placement` | `top`, `bottom`, `both`; default `bottom` |
| `display` | `icon` or `text`; default `icon` |
| `showCount` | Shows the current item and total; default `true` |
| `controls` | Individually enables `first`, `previous`, `next`, `last` |
| `icons` / `iconSize` | React Icons tags and CSS size; colors follow the theme |
| `labels` | Text or language map for the actions and `pages` |
| `items` | Ordered list with integer `routeId` of the same content type |
| `items[].title` / `description` | Language maps that replace the item's metadata |

- Each container keeps its own selection; changing page keeps it in place and only scrolls it back into view when its top is above the screen.
- Buttons without a destination are disabled; disabled pagination shows the original route. Invalid references are reported in the console, sources without authorization are excluded, and another route's pagination is not expanded.
- In focus mode, Markdown pagination remains available and switching files goes back to the first section. Ctrl+K indexes the items of containers that have a menu destination. The selection resets when changing language or version, or reloading.
- Switching media replaces the previous player, keeping exclusive playback.

The validation example is in Guides > Read and explore > Paginated containers example (page 50).

## Back to top

There are two different buttons.

**The page arrow** uses `site.backToTop`. It appears on documentation pages and in the introductory guide only when the page scrolls and is at least `minPageHeightViewports` screens tall:

```json
{ "site": { "backToTop": { "enabled": true, "minPageHeightViewports": 3 } } }
```

`enabled: false` hides it; the threshold accepts a finite number greater than 1 (otherwise 3 applies). `site.documentNavigation.position` (`left`, `center` or `right`, default `center`) positions the Previous, Next and Back to top group in the footer, without changing the arrow's visibility rules.

**The button at the end of a container** uses `site.containerBackToTop` for all containers, or `backToTop` on a container's route. It is off by default:

```json
{ "id": 55, "pdf": { "pathPdf": { "en": "gitpagedocs/docs/versions/<version>/en/pdfs/reference.pdf" } }, "backToTop": { "enabled": true, "display": "text" } }
```

| Option | Values and behavior |
| --- | --- |
| `enabled` | `true` or `false`; default `false` |
| `minPageHeightViewports` | Minimum page height in screens: finite number greater than `1`; default `3` |
| `alignment` | `left`, `center` or `right`; default `right`. Next to a pagination, it follows that pagination's alignment |
| `display` | `icon` or `text`; default `icon`. The text comes from the `langmenu` entry `backToTop` |
| `icon` / `iconSize` | React Icons tag and CSS size; defaults `FiArrowUp` and `20px` |

- Each route option wins over the same site option; a missing or invalid option falls through to the next, down to the defaults.
- `backToTop` inside `routeDefaults` turns the button on for all routes in the version; a route with its own `backToTop` replaces the one from `routeDefaults` entirely.
- The button goes back to the top and moves keyboard focus there, without animation for those who asked for reduced motion. In a paginated container, it ends the row of controls; with `placement: "top"`, it stays at the end. It does not appear in fullscreen.
- The keys are the same in `.json`, `.js`, `.ts`, `.xml`, `.txt` and `.ini`:

```ini
[site.containerBackToTop]
enabled = true
minPageHeightViewports = 4
alignment = center
display = text
```

## Fullscreen

Expanding a video, an audio track or an HTML page preserves the selected file and the same player or iframe instance. The viewer requests native fullscreen when it is available; Esc or the browser's controls close it and sync the URL. If fullscreen is unavailable or denied, the content expands within the page, with a close button and Esc. Markdown and PDF keep their own reading behavior.
