# The gitpagedocs/ folder: config.json, languages, versions and pages

The `gitpagedocs/` folder is the contract between your project and the Git Page Docs viewer. The `gitpagedocs` CLI writes to it, and the site reads from it, only **data**: the site configuration, the interface texts per language, the icon and the documentation versions. The CLI never generates `index.html` or `index.js`: the viewer is what draws the pages.

This page describes each file in the folder, the keys they accept, the compact format in which the CLI writes them, the `gitpagedocsconfig` file that changes the folder's name and what happens to what you wrote when the CLI writes the site again.

## Folder structure

```text
gitpagedocs/
  config.json                      # site configuration: site + versionControl
  langs/
    en.json                        # interface texts in English (langmenu + translations)
    pt.json
    es.json
  icon.svg
  docs/
    versions/
      0.0.59/
        config.json                # version configuration: routes, menus, order
        en/
          md/getting-started.md    # Markdown pages
          html/...                 # HTML pages
          mmd/...                  # diagrams
          code/...                 # programs
          pdfs/...                 # PDFs
          audio/...                # audio
          downloads/...            # lists of files to download
          home/...                 # cover
          links/...                # lists of links
        pt/...
        es/...
      0.0.58/
      ...
```

Inside each language folder of a version, files are separated by content type. The path of a file always follows the form:

```text
gitpagedocs/docs/versions/<version>/<language>/<type>/<file>
```

where `<type>` is `md`, `html`, `mmd`, `code`, `pdfs`, `audio`, `downloads`, `home` or `links`. For example, the PDF guide included in the current version is at `gitpagedocs/docs/versions/0.0.59/en/pdfs/gitpagedocs-project-guide.pdf`.

Paths written inside the configurations always start with `gitpagedocs/`, even when the folder has another name in your project: in these paths, `gitpagedocs` stands for the documentation folder (see [The gitpagedocsconfig file](#the-gitpagedocsconfig-file)).

The diagram shows how the files reference each other:

```mermaid
flowchart TD
  P["gitpagedocsconfig (project root, optional)"] -->|names the folder| C
  C["gitpagedocs/config.json"] -->|site.languages| L["langs/&lt;language&gt;.json"]
  C -->|site.iconPath| I["icon.svg"]
  C -->|"versionControl.versions[].path"| V["docs/versions/&lt;version&gt;/config.json"]
  V -->|"routesMd[].path"| M["&lt;language&gt;/md/*.md"]
  V -->|"routesPdf[].pdf.pathPdf"| F["&lt;language&gt;/pdfs/*.pdf"]
  V -->|other routes* lists| O["html/, mmd/, code/, audio/, ..."]
  C -->|layoutsConfigPath| G["gitpagelayouts/config.json (local layouts)"]
```

## Accepted formats for the configuration

The main configuration is looked up in this order, and the first file found is used:

| File | How it is read |
| --- | --- |
| `config.json` | JSON |
| `config.js` | The `export default` literal, read as data |
| `config.ts` | The `export default` literal, read as data |
| `config.xml` | XML elements as keys |
| `config.txt` | `path.to.key = value` lines |
| `config.ini` | `key = value` lines grouped in `[sections]` |

The CLI always writes `config.json`; the other formats are read, but never rewritten by it.

No script is executed, except in the build of the site, which runs the main `config.js` or `config.ts`. From a `.js`, `.mjs` or `.ts` file, only the literal assigned to `export default` is read, which may come directly, wrapped in a helper function call or through a constant:

```ts
const config = defineConfig({
  site: { name: "My project", defaultLanguage: "pt" },
});
export default config;
```

Template expressions (`${...}`) are not accepted. A file can have up to 200,000 characters and up to 32 levels of nesting.

The other forms follow these rules:

- **XML**: does not accept a document type declaration (`<!DOCTYPE`). An element with only text is a value, an element with only `<item>` is a list, and the others are objects. The `type` attribute forces `string`, `list` or `object`.
- **`.txt` and `.ini`**: each line has the form `site.footerEnabled = true`. Lines starting with `#` or `;` are comments. In `.ini`, `[site]` puts the following keys inside `site`, and `[]` returns to the top level.

In all formats, a value that JSON understands (`true`, `10`, `"texto"`, `[...]`) is read as JSON, and any other text is read as is.

### A configuration across several files: `extends`

Any configuration file can name others in `extends`, with a path or a list of paths. The named files are read and merged in the order they appear, and the file's own keys are applied last. A named file can, in turn, extend others.

```json
{ "extends": ["site-base.json", "versions.ini"], "site": { "name": "My project" } }
```

The merge follows three rules:

- objects are merged key by key;
- lists are concatenated, one after the other;
- any other value replaces the previous one.

The named files must be inside the folder of the file that names them. Absolute paths, addresses and `..` are refused. The viewer accepts at most 4 levels of `extends` and 128 files per configuration. A file that extends itself is reported.

## config.json: the site configuration

The `config.json` at the root of the folder has two parts:

- `site`: the appearance and behavior of the site;
- `versionControl`: the list of documentation versions.

Below is an excerpt in the compact format in which the CLI writes it:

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

### `site` keys

The table shows the values the CLI writes in a new site.

| Key | Generated value | What it is for |
| --- | --- | --- |
| `name` / `headerName` | `"Git Page Docs"` | Name of the site and of the header |
| `defaultLanguage` | `"en"` | Language in which the site opens |
| `languages` | `en`, `pt`, `es` active | Registered and enabled languages (see [Languages](#languages-sitelanguages-and-langs)) |
| `hideThemeSelector` | `false` | Hides the theme selector |
| `defaultTheme` / `defaultThemeMode` | `"aurora-dark"` / `"dark"` | Initial theme and mode |
| `iconPath` | `"/icon.svg"` | Site icon |
| `projectLink` | repository link | Project link in the header |
| `rendering` | `https://<owner>.github.io/<repo>/` | Public address of the site |
| `repositorySearchHome` | `true` | The home page is the repository search |
| `layoutsConfigPathOfficial`, `layoutsConfigPathOfficialUrl`, `layoutsConfigPathTemplatesOfficial`, `layoutsConfigPath`, `layoutsConfigPathTemplates` | depending on the layouts mode | Where the layouts come from (see *Themes, layouts and animated backgrounds*) |
| `backgroundEffects` | `{ enabled: true, overrides: { accessibility: { showPauseButton: true } }, themes: {} }` | Animated backgrounds |
| `backToTop` | `{ enabled: true, minPageHeightViewports: 3 }` | Back-to-top arrow |
| `documentNavigation` | `{ position: "center" }` | Position of Previous/Next |
| `containerPagination`, `containerBackToTop`, `markdownMarkers` | objects | Pagination, container top and markers |
| `activeNavigation` | `true` | Quick navigation and Ctrl+K |
| `focusMode` | `enabled`, `copyEnabled`, `downloadEnabled`, `sectionNavigationEnabled`, `documentNavigationEnabled`, all `true` | Focus mode |
| `nestedMenusEnabled` | `true` | Nested or flat menus |
| `routeGuide` | `true` | Navigation trail (*breadcrumbs*) |
| `routeGuideBrandPositionDefault` / `routeGuideBrandContainerTopDefault` | `"center"` / `false` | Position of the heading index; with `true` in the second one, it sits above the content |
| `pdf` | `enabled`, `previewEnabled`, `downloadEnabled`, `openInNewTabEnabled`, all `true` | PDF actions |
| `accessibility` | `{ enabled: true, narration: { enabled: true, defaultRate: 1, defaultVolume: 1 } }` | Native narration |
| `footerEnabled`, `footerLinkName`, `footerLinkUrl`, `footerDateMode`, `footerDateCustom` | `true`, `"GitPageDocs"`, link, `"browser"`, `""` | Footer |
| `audioPlayerEnabled`, `audioAutoPlayOnLoad`, `audioLoopEnabled`, `audioSequentialPlayback`, `audioPopoverHideSource`, `audioPopoverShowMinutes`, `audioTracks` | `true`, `false`, `false`, `false`, `false`, `true`, two tracks | Header radio |
| `mediaExclusivePlayback` | `true` | Only one sound plays at a time |
| `aiChatEnabled`, `aiChatAutoLockSeconds`, `aiChatEraseOnLock` | `true`, `10`, `true` | AI chat (see *AI chat on the site and the /ai console*) |
| `docsAccess` | `{ enabled: false, publicKey: "" }` | Documentation password, written by `gitpagedocs password` |
| `tocScrollMaxHeightDesktop` / `tocScrollMaxHeightMobile` | `"min(65vh, 400px)"` / `"min(45vh, 280px)"` | Height of the table of contents |

The generated addresses depend on `--owner` and `--repo`:

- `rendering` is `https://<owner>.github.io/<repo>/`. For the repository named `<owner>.github.io`, it is the root `https://<owner>.github.io/`. Without a repository, it stays as the official site.
- `layoutsConfigPath` points, in local layouts mode, to `https://github.com/<owner>/<repo>/blob/HEAD/gitpagelayouts/config.json`. Without a repository, it points to the relative path `gitpagelayouts/config.json`.

### Icons in the compact format: `site.icons`

Each control of the site (menu, selectors, PDF, chat, audio, ...) has a configurable icon. To avoid repeating the same values in each icon, they are all kept in `site.icons`:

- `defaults` holds the common values: `reactIcon`, `colorDark`, `colorLight`, `size`, `imgDark`, `imgLight`, `imgWidth`, `imgHeight`;
- each icon writes its `tag` and only what differs from the defaults;
- `null` removes a field inherited from `defaults`.

```json
"icons": {
  "defaults": { "reactIcon": true, "colorDark": "currentColor", "colorLight": "currentColor", "size": "22px" },
  "navMenuOpen": { "tag": "LuMenu" },
  "versionLinks": { "tag": "LuGitBranch" },
  "pdfDownload": { "tag": "LuDownload", "reactIcon": false }
}
```

With `reactIcon: false`, the control shows the translated text or the configured image instead of the icon. Icon names start with a lowercase letter, such as `navMenuOpen`, `pdfOpenInNewTab` and `backgroundAnimationPause`.

### `versionControl`: the versions

`versionControl.updateDateFormat` says, for each language, how to show a version's date. The accepted tokens are `yyyy`, `yy`, `MMMM`, `MMM`, `MM`, `M`, `dd`, `d`, `HH`, `H`, `mm` and `ss`; text in single quotes is copied as is.

Each item of `versionControl.versions` describes a version:

| Key | What it is for |
| --- | --- |
| `id` | Version number, shown in the selector |
| `path` | Version configuration, for example `gitpagedocs/docs/versions/0.0.59/config.json` |
| `projectLink` | Repository link |
| `previewProject` | Project preview link |
| `updateDate` | Date in ISO (`"2026-12-06"`), formatted per language |
| `branch`, `release`, `commit` | Lists of `{ "name", "url" }`; a text with a single address is also accepted, and an empty list hides the category |
| `sourceViewer`, `sourceViewerPath` | Code viewer of the version; in user repositories, `sourceViewerPath` uses `.../tree/HEAD` |

A version with named links:

```json
{ "id": "0.0.16", "path": "gitpagedocs/docs/versions/0.0.16/config.json", "branch": [{ "name": "main", "url": "https://github.com/Vidigal-code/git-page-docs/tree/main" }], "release": [{ "name": "v0.0.16", "url": "https://github.com/Vidigal-code/git-page-docs/releases/tag/v0.0.16" }], "commit": [] }
```

The version selector only appears when the list has two or more distinct `id`s. Entries with the same `id` count only once, and the first one prevails.

## The configuration of a version

Each `docs/versions/<version>/config.json` says what the version shows: the routes (the pages), the menus that lead to them and the order of the content types. The top-level keys are:

| Content type | Route list | Menu list | Key in `hierarchyPage` / `hierarchyMenu` |
| --- | --- | --- | --- |
| Markdown | `routesMd` | `menusHeaderMd` | `md` |
| Code viewer | `routesSourceViewer` | `menusHeaderSourceViewer` | `sourceViewer` |
| HTML | `routesHtml` | `menusHeaderHtml` | `html` |
| Video | `routesVideo` | `menusHeaderVideo` | `video` |
| Audio | `routesAudio` | `menusHeaderAudio` | `audio` |
| PDF | `routesPdf` | `menusHeaderPdf` | `pdf` |
| Mermaid | `routesMmd` | `menusHeaderMmd` | `mmd` |
| Code | `routesCode` | `menusHeaderCode` | `code` |
| Downloads | `routesDownloads` | `menusHeaderDownloads` | `downloads` |
| Cover | `routesHome` | `menusHeaderHome` | `home` |
| Links | `routesLinks` | `menusHeaderLinks` | `links` |

Besides these, the version configuration accepts:

- `auth`: the access keys and the providers of the authorized routes;
- `pages`: pages composed of ordered blocks;
- `hierarchyPage` and `hierarchyMenu`: the order of the content types on the page and in the menu;
- `routeDefaults`: the values common to all routes, described just below.

Each route and container type is described in *Page content: Markdown, HTML, video, audio and other containers*.

A Markdown route links an `id` to one file per language. The corresponding menu entry has, per language, a `title` and a `pathClick`:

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

`pathClick` accepts three forms:

- the path of a file;
- `page:<id>`, which opens a route's page;
- `url:<address>`, which opens the page of the HTML route that has that `url`.

A menu item can have `submenus`, with no depth limit.

### `routeDefaults`: the compact format of routes

Routes share many settings: the CSS of the title and description, positions, visibility, margins, `blockLink` and `browseAll`. In the compact format, these values are stored only once in `routeDefaults`, and each route keeps only what is its own:

```json
{
  "routeDefaults": { "titlePosition": "center", "titleIsVisible": true, "descriptionPosition": "center", "descriptionIsVisible": true, "fullscreenEnabled": true, "blockLink": true, "browseAll": false },
  "routesMd": [
    { "id": 1, "path": { "en": "gitpagedocs/docs/versions/1.0.0/en/md/getting-started.md" } },
    { "id": 2, "path": { "en": "gitpagedocs/docs/versions/1.0.0/en/md/overview.md" }, "titlePosition": "left" }
  ]
}
```

When loading the configuration, the viewer expands `site.icons` and `routeDefaults` (module `@gitpagedocs/tools/config-format`). A value written in the route itself wins over the one in `routeDefaults`.

## Keys from earlier formats

Some keys used by older versions of the project have changed names. The viewer **does not draw** a configuration that still has one of them: instead, it shows the keys found so that the documentation can be generated again. Some examples:

| Old name | Current name |
| --- | --- |
| `VersionControl` | `versionControl` |
| `routes-md`, `routes-source-viewer`, `routes-html`, ... | `routesMd`, `routesSourceViewer`, `routesHtml`, ... |
| `menus-header`, `menus-header-md`, ... | `menusHeader`, `menusHeaderMd`, ... |
| `path-click` (in menus) | `pathClick` |
| `PathConfig`, `UpdateDate`, `PreviewProject` (in versions) | `path`, `updateDate`, `previewProject` |
| `source-viewer`, `source-viewer-path` | `sourceViewer`, `sourceViewerPath` |
| `site.ThemeDefault`, `site.ThemeModeDefault`, `site.FocusMode` | `site.defaultTheme`, `site.defaultThemeMode`, `site.focusMode.enabled` |
| `site.layoutsConfigPathOficial` | `site.layoutsConfigPathOfficial` |
| any `site` key starting with an uppercase letter (the old `Icon*`) | `site.icons` |
| a name in `site.icons` starting with an uppercase letter | the same name with a lowercase initial |

`gitpagedocs doctor` points out the first old keys in a folder. Running `gitpagedocs` again rewrites the configuration in the current format (see [What a new write preserves](#what-a-new-write-preserves)).

## Languages: `site.languages` and `langs/`

The interface texts are not in `config.json`. They are in one file per language, and `site.languages` registers the languages, in menu order, enabling (`true`) or disabling (`false`) each one:

```json
{ "site": { "languages": { "en": true, "pt": true, "es": false } } }
```

Each language can also indicate its file, with the form `{ "enabled": true, "path": "..." }`. Without a path, the file is `langs/<language>.json`. A language file can end in `.json`, `.js`, `.mjs`, `.ts`, `.xml`, `.txt` or `.ini`, and must be inside the repository.

A disabled language disappears from the selector, and its texts are not loaded, even if there are pages in it.

Each `langs/<language>.json` has two parts:

- `langmenu`: the texts of the header, the search, the code viewer, the audio player, the AI chat and the documentation password, plus the name of each language for the selector;
- `translations`: `notFound`, `navigation` and `footer`.

Texts written directly in `site.langmenu` and `translations` still work, but the files in `langs/` win when both exist. A missing key is filled in with the default text of the current version.

### Language commands

The `config languages` and `config language` commands change only `site.languages` and preserve the rest of the file:

```bash
gitpagedocs config languages                     # lists the registered languages
gitpagedocs config language es off               # disables Spanish
gitpagedocs config language es on                # enables it again
gitpagedocs config language es path gitpagedocs/langs/es.json
gitpagedocs config language pt-BR add            # registers a new language at the end of the menu
gitpagedocs config language pt-BR remove         # removes it from the registry; the file stays
```

These commands follow a few rules:

- A language name has 2 to 32 letters, digits, `-` or `_`, such as `en`, `pt-BR` or `Portuguese`.
- The last enabled language cannot be disabled or removed: a site always has one.
- The `defaultLanguage` language cannot be removed. Choose another default first.
- `add` creates the new language's file from the file of an existing language, and adds the new language's name to `langmenu`. A file that already exists, or that is a script, is not overwritten.

To add a language by hand, create `gitpagedocs/langs/<language>.json` and add `"<language>": true` to `site.languages`.

## The gitpagedocsconfig file

A project's default folders are `gitpagedocs/` (the documentation) and `gitpagelayouts/` (the local layouts). A project that uses other names declares this in a file at the **repository root**, called `gitpagedocsconfig`:

```json
{ "gitpagedocs": "docs", "gitpagelayouts": "layouts" }
```

The file names looked up include `gitpagedocsconfig.json`, `gitpagedocsconfig.xml`, `gitpagedocsconfig.js` and `gitpagedocsconfig.ts`, in that order.

This file is different from the dotted `.gitpagedocsconfig`, which stores the CLI settings in the user's folder (see *The .gitpagedocsconfig file, key by key*).

The CLI handles it as follows:

- With the default folders, no file is needed, and the CLI does not create one.
- With another folder, the CLI creates `gitpagedocsconfig.json`, or updates it when it points to other folders. The file's other keys are kept.
- The `gitpagelayouts` key is only written when the layouts folder is not the default, or when the file already named it: naming it makes the site expect layouts there.
- A `gitpagedocsconfig` in XML, JavaScript or TypeScript belongs to the author and is not rewritten. If it points to folders different from those used in the run, the command stops and asks you to change the folders in the file.

A folder must be inside the project. The CLI refuses paths outside the project, the project folder itself and names with characters other than letters, numbers, `.`, `_` and `-`.

## What a new write preserves

You can run the CLI again on a folder that already has documentation. It reads what already exists, merging the `extends` files, and changes only what the run decides.

If the existing `config.json` cannot be read, the command stops, with the message *Fix it, or delete it to have a new one written, then run the command again*. It does not continue, because that would erase, among other things, the documentation password.

```mermaid
flowchart TD
  A[gitpagedocs or gitpagedocs ai] --> B{config.json exists?}
  B -- no --> N[Writes the complete site]
  B -- unreadable --> X[Stops and asks to fix or delete]
  B -- earlier format --> O[Rewrites in the current format, keeping only site.docsAccess]
  B -- current format --> K[Keeps the file and changes only what the run decides]
  K --> V{Does the run write versions?}
  V -- yes --> R[Asks, makes a backup and replaces the affected versions]
  V -- no --> S[Keeps the version list and updates only unchanged links]
```

### Site configuration

In a configuration in the current format, everything in the file stays, including the settings you removed. Only these change:

- the names (`name`, `headerName`, `footerLinkName`) and the links (`projectLink`, `footerLinkUrl`, `rendering`), and only when they remain as an earlier generation wrote them: a value you edited by hand is kept;
- the source of the layouts (`layoutsConfigPathOfficial`, `layoutsConfigPath`, `layoutsConfigPathTemplates`), when the run chooses the layouts, and the addresses of the official layouts (`layoutsConfigPathOfficialUrl`, `layoutsConfigPathTemplatesOfficial`), if you did not change them;
- the languages and `defaultLanguage`, when the run writes the documentation with AI.

The texts in `langs/`, the icon and the layouts stay as they are. Missing files are created, except the ones of a layouts folder that already has its `config.json`.

A version list kept in another file, which `config.json` extends, remains in that file.

A configuration in an earlier format is written again. Only `site.docsAccess`, the password protection, is carried over from it.

### Initial site (`gitpagedocs`)

The `gitpagedocs` command without a subcommand writes the initial site, with the sample documentation that comes with the CLI.

- If the folder already shows a documentation, its versions stay. Only the repository links and the run's layouts reach it, along with the missing files.
- Versions the site cannot show (in an earlier format, or that no configuration lists) give way to those of the sample. A version with the same number as a sample version is written again; the others are removed.
- The demonstration protections of the authorized routes only go into the official sample. A site generated with `--owner` and `--repo` is public.

### Documentation written with AI (`gitpagedocs ai` / `document`)

The version written is the one from the project's `package.json`, or `1.0.0`. In that version's folder, the CLI writes:

- one Markdown file per page and per language, in `<language>/md/<slug>.md`;
- the version configuration, with one route in `routesMd` and one entry in `menusHeaderMd` per page, in page order. The other lists stay empty, and `pages` is `[]`.

The page files are written before the configuration that lists them, which is written last.

Languages and versions are handled as follows:

- The languages in which the pages were written are enabled, in that order. The other languages the CLI knows stay registered, but disabled, and the languages you registered stay as they are.
- The site opens in the documentation's main language, unless you chose another language in which it was also written.
- The project's earlier versions that the site can still show remain listed after the new one if `config.versionControl` is on, which is the default. With it off, they are removed.
- In a rewritten version entry, what you added stays. Only `path`, `updateDate` and the unchanged links are updated.

Before replacing anything, the run calculates what is lost:

- **rewritten versions**: those with the same number as the new one;
- **removed versions**: those that are no longer listed;
- **sample documentation versions**: give way to the project's without asking.

For the first two, the run says what it replaces or removes and asks for confirmation. Where no one can answer, it stops, unless `config.overwrite` is `true`:

```bash
gitpagedocs config set config.overwrite true
```

With `config.backup` enabled, `config.json` and the folders of the replaced versions are copied first, to a backup folder named after the moment of the copy, such as `2026-12-19T17-30-05-123Z`. Only the 5 most recent backups are kept; anything else in that folder is left intact.

Only folders inside the documentation folder are deleted. If the write fails after the backup, the error message says where the backup is.
