# The site viewer: search, navigation, languages and password

The viewer shows in the browser the documentation that the CLI writes to the `gitpagedocs/` folder. It is the private package `@gitpagedocs/frontend`, in the `frontend/` folder of the monorepo, built with Next.js 15 (App Router), React 19 and TypeScript. It reads `config.json`, the language files and the version settings, builds the menu and shows each page with its containers. It also controls who can see each route and, if configured, asks for a password before showing any content.

This page explains what the visitor finds on the site: the search home page, the addresses, navigation, languages, versions and access. Themes and animated backgrounds, the AI chat and the content types have their own pages: **Themes, layouts and animated backgrounds**, **AI chat on the site and the /ai console** and **Page content: Markdown, HTML, video, audio and other containers**.

## Two site modes: repository search or documentation

The same viewer works in two modes:

- **Repository search**: the home page asks for a GitHub owner and repository and opens that repository's documentation. This is the mode of the official site, `https://vidigal-code.github.io/git-page-docs/`.
- **Project documentation**: the home page is already the documentation, and each version also has its own address, `/v/<version>/`.

The mode is decided at build time by the `GITPAGEDOCS_REPOSITORY_SEARCH` variable. The rule is in `frontend/src/shared/lib/repository-search/is-repository-search-enabled.ts`:

| `GITPAGEDOCS_REPOSITORY_SEARCH` | `GITHUB_ACTIONS` | Home page |
| --- | --- | --- |
| `false` | any value | project documentation |
| `true` | any value | repository search |
| absent | `true` (GitHub Pages build) | repository search |
| absent | absent or another value | project documentation |

Even with the search on, the home page shows the documentation when `site.repositorySearchHome` is `false` and in the GitHub Pages builds of projects other than `git-page-docs`.

The publishing workflow that the CLI writes builds a project's site with `GITPAGEDOCS_REPOSITORY_SEARCH=false`, that is, in documentation mode.

To try both modes locally, run at the root of the repository:

```bash
pnpm dev        # repository search at http://localhost:3000/git-page-docs/
pnpm dev:e2e    # opens the local documentation directly
```

You can also pin the mode in the `frontend/.env` file, created from `frontend/.env.example`:

```env
GITPAGEDOCS_REPOSITORY_SEARCH=true
GITPAGEDOCS_PATH=
```

| Variable | Use |
| --- | --- |
| `GITPAGEDOCS_REPOSITORY_SEARCH` | `true` shows the search on the home page; `false` opens the documentation |
| `GITPAGEDOCS_PATH` | Optional subpath of the address, in local development (`localhost:3000/<path>`) and on GitHub Pages (`/<repo>/<path>`) |

The viewer is always built from the root of the repository. That way the loaders find `gitpagedocs/` through `process.cwd()`.

## Repository search

In search mode, the home page shows a form with two fields and a button:

- **owner** (`id="repo-owner"`), for example `Vidigal-code`;
- **repository** (`id="repo-name"`), for example `git-page-docs`;
- **search**, which opens that repository's documentation at `/{owner}/{repo}/`.

The labels and help texts of the fields come from the interface texts of the active language.

The visitor carries the chosen theme over to the target documentation, including light or dark mode, as long as the target's catalog has that theme. If it does not, the default theme and mode configured on the target apply. The pause button for the animated background is in the header of the search page.

Three standalone pages exist only in this mode:

- `/introduction-guide`, the introduction guide;
- `/code-studio`, the editor of code examples;
- `/source-viewer`, a repository's code browser, described in [Standalone code viewer](#standalone-code-viewer).

The `/ai` AI console is also a standalone route. It has its own page: **AI chat on the site and the /ai console**.

## Routes and URL parameters

### Path structure

| Path | What it opens |
| --- | --- |
| `/` | Repository search (in search mode) or the project documentation |
| `/{owner}/{repo}/` | Documentation of `owner/repo`, in the default version |
| `/{owner}/{repo}/v/{version}/` | Documentation of `owner/repo`, in a fixed version |
| `/v/{version}/` | The project's own documentation, in a fixed version |
| `/source-viewer/{owner}/{repo}/tree/{branch}/{path}` | Standalone code viewer (only in search mode) |
| `/code-studio` | Editor of code examples (only in search mode) |
| `/introduction-guide` | Introduction guide (only in search mode) |
| `/ai` | AI console |
| `/introduction-guide` | Introduction guide (search mode only) |

The viewer always reads the address starting from the subpath where the site is published. For example, a site published with `--path docs` reads the part of the address that comes after `/<repo>/docs`. An address outside that subpath does not point to any repository. The version comes from the `/v/<version>/` segment or, if it is missing, from the `version` parameter.

### Pages generated in the static build

In documentation mode, the build generates a page for each version listed in `versionControl.versions` of `config.json`, in the format `/v/<version>/`. Outside GitHub Pages, it also generates the `/{owner}/{repo}/` and `/{owner}/{repo}/v/<version>/` paths for the repository given in `site.projectLink` or in `package.json`.

In the GitHub Pages build, a repository's address is not generated in advance. GitHub Pages answers those addresses with the 404 page, and that page reads the address and opens the documentation. In search mode, the build generates only the home page.

### Query parameters

| Parameter | Values | Effect |
| --- | --- | --- |
| `lang` | a language of the site, such as `pt` | Language of the interface and content |
| `theme` | layout id, for example `aurora-dark` | Active theme; always appears in the URL |
| `modetheme` | `dark`, `light` | Theme mode (legacy; `theme` takes precedence) |
| `version` | for example `0.0.22` | Version (alternative to the `/v/...` path) |
| `menu` | a language of the site, such as `pt` | Language used to locate the page; use with `id` or `name` |
| `id` | route id, for example `1` | Opens the page by route id |
| `name` | slug, for example `getting-started` | Opens the page by file name |
| `mdfull` | a language of the site, such as `pt` | Full-screen Markdown |
| `htmlfull` | a language of the site, such as `pt` | HTML of a `routesHtml` entry in full screen |
| `file` | path, together with `mdfull` or `htmlfull` | File shown in full screen |
| `videofull` | a language of the site, such as `pt` | Full-screen video |
| `audiofull` | a language of the site, such as `pt` | Full-screen audio |
| `slug` | video or audio id, together with `videofull` or `audiofull` | Identifies the media |
| `only` | `md`, `source-viewer`, `html`, `video`, `audio`, `pdf`, `mmd`, `code`, `downloads`, `home`, `links` | Shows only that content, without the rest of the site; use with `menu` and `id` |
| `authRoles` | comma-separated list | Roles added to the session (see [Authorized routes](#authorized-routes)) |
| `#heading-id` | anchor | Scrolls to a Markdown heading |

### Examples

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

A heading's anchor is the heading text in lowercase, without punctuation and with spaces replaced by `-`. So `## Prerequisites` becomes `#prerequisites`.

### Full screen from the URL

The `videofull`, `audiofull` and `htmlfull` parameters open the video, audio or HTML in a panel that covers the page. The container's expand button requests the browser's native full screen when it is available. Escape or the browser controls close full screen, and the URL is updated. If native full screen is not available or is denied, the same content expands within the page, with a close button, and Escape still works. When opening and closing, the selected file and the same player or iframe instance are kept.

A container also offers a link to open only that content in a new tab, with the label `openContentOnly` ("Open only this content in a new tab"). When the content cannot be shown, the tab displays the label `contentOnlyUnavailable`.

### Standalone code viewer

The code viewer imitates GitHub's repository browsing:

- a header with the repository and the branch;
- folder breadcrumb and directory tables;
- expandable folders in the sidebar;
- the root README right below the listing.

When a file is selected, the code or the Markdown preview fills the main panel.

```text
https://vidigal-code.github.io/git-page-docs/source-viewer/Vidigal-code/git-page-docs/tree/main/frontend/src
```

Next to the GitHub link there is a back button (label `sourceViewerBackLabel`). It returns to the site root and keeps the current appearance, for example `/?theme=skyline-dark&modetheme=dark`.

## How the documentation shell decides what to show

The `DocsShell` component (`frontend/src/widgets/docs-shell/docs-shell.tsx`) receives the loaded data and decides what appears on screen. First, the documentation password. Then, the standalone view of a single piece of content. Finally, the full shell with sidebar, content and overlays.

```mermaid
flowchart TD
    A[Visited address] --> B{Search mode and path /}
    B -- yes --> S[Search form: owner + repository]
    S --> C
    B -- no --> C[Loads config.json, languages and version configuration]
    C --> D{site.docsAccess active?}
    D -- loading --> L[Empty screen with the theme colors]
    D -- locked --> G[Full-screen password gate]
    G -- correct password or private key --> E
    D -- unlocked or disabled --> E{Standalone view requested?}
    E -- yes --> V[Only the requested content]
    E -- no --> F[Shell: sidebar, content, footer, overlays]
    F --> R{Route accessible?}
    R -- no --> P[First accessible page]
    R -- yes --> X[Requested page]
```

If the requested page is not accessible with the current credentials, the shell shows the first accessible page. When the page changes, the window scrolls smoothly to the top.

## Navigation

### Sidebar menu, breadcrumb and lock

The sidebar shows the menu built from the version's `menusHeader*`:

- **Nested sections.** `submenus` can have several levels, with no depth limit. A parent section can have its own document: clicking the title opens that document, and the arrow next to it expands the children. `site.nestedMenusEnabled: false` shows all destinations in a flat list.
- **Breadcrumb.** The breadcrumb sits above the document, and each ancestor leads to its document. It is controlled by `routeGuide`, with precedence route > version defaults > site.
- **Collapsed sidebar.** The sidebar can be collapsed into a narrow rail. On mobile, the menu opens in a drawer.
- **Navigation lock.** With the lock open, Previous and Next center the active item within the sidebar or drawer, within the available scroll range. Opening the menu, unlocking it or resizing the window also centers the item. The document does not scroll along with the menu. With the lock closed, the menu keeps its position.

With the lock open, each page change centers the active item in the menu again. Between two changes, and with the lock closed, manual scrolling is preserved. The lock preference is stored per site.

### Previous, Next and back to top

The document footer shows Previous (`documentPrevious`, icon `LuChevronLeft`) and Next (`documentNext`, icon `LuChevronRight`). They follow the linear order of the menu and skip routes the visitor cannot open. The footer appears when there is more than one destination, and the unavailable direction is disabled.

The position of the Previous, Next and Back to top group is set in `config.json`:

```json
{ "site": { "documentNavigation": { "position": "center" }, "backToTop": { "enabled": true, "minPageHeightViewports": 3 } } }
```

- `documentNavigation.position` accepts `left`, `center` or `right`. The default is `center`, which also applies to a missing or invalid value.
- The back-to-top arrow only appears on a scrollable page that is at least `minPageHeightViewports` screen heights tall. The value must be a finite number greater than 1; otherwise, `3` applies. `enabled: false` hides the arrow.

### Quick navigation (Ctrl+K)

Ctrl+K, or ⌘K on macOS, opens a search box with all menu destinations and the items of paginated containers. Choosing a paginated item opens that file in the container it belongs to. The box shows keyboard hints for navigating, selecting and closing with Esc. `site.activeNavigation` independently controls the quick navigation button and the Ctrl+K shortcut.

### Focus mode

Focus mode opens the page's Markdown in a reading dialog. It only appears on pages that have a Markdown document; media-only, code-only or untranslated routes do not offer the button. It is enabled with `site.focusMode.enabled`, and the other `site.focusMode` keys independently turn the features below on and off:

- copying and downloading the Markdown source (copying always covers the whole document);
- section navigation;
- document navigation.

Focus mode has eight buttons: first, previous, next and last document, and first, previous, next and last section. Each navigation option controls its group of four buttons. When the document changes, the reader stays open and starts again at the first section. With `sectionNavigationEnabled: false`, the whole document is visible at once.

The authorized Markdown blocks of a composite page appear in order, and pagination of Markdown containers remains available inside focus mode. Narration reads only the section shown and stops when the section or document changes, or when entering or leaving focus mode.

Opening quick navigation, the version links, the information panel or focus mode closes any other open panels.

### Control icons

The language, theme, version, focus, Ctrl+K and footer controls use icons by default. Each one is configured in `site.icons` with `tag`, `size`, `colorDark` and `colorLight`. `reactIcon: false` replaces the icon with the translated text. In a compact configuration, omitted values come from `icons.defaults`:

```json
{ "site": { "icons": { "defaults": { "reactIcon": true, "size": "22px" }, "versionSelector": { "reactIcon": false } } } }
```

## Language selector

The language selector appears when more than one language is available. On screens with a mouse, it is a dropdown list that opens on hover; on small screens, it is a centered dialog. It follows the colors of the active theme. In the list, each option shows the name of the language; in the dialog, its code in uppercase too (`EN`, `PT`, `ES`).

Languages are turned on and off in `site.languages`, in the order they appear in the menu:

```json
{ "site": { "languages": { "en": true, "pt": true, "es": false } } }
```

A language set to `false` disappears from the selector and its texts are not loaded, even if its documents exist. The interface texts for each language are in `gitpagedocs/langs/<lang>.json`. To create a new language, see **The gitpagedocs/ folder: config.json, languages, versions and pages**.

The language can also be chosen from the URL, with `?lang=pt`. The visitor's choice is stored in the browser, per site.

## Version selector and version links

The version selector lists the `id` values of `versionControl.versions`. It is hidden when there is at most one distinct `id`: entries with the same `id` are merged, and the first one applies. The language and theme selectors do not depend on the number of versions.

The default icon is `LuGitBranch`. With `reactIcon: false`, the button shows the text of the selected version. The selector's accessible name is translated, and the tooltip shows the selected version.

When a version is chosen:

1. the choice is saved to `localStorage`, under a key specific to the site;
2. the viewer goes to the version's address, `/v/<version>/` or `/{owner}/{repo}/v/<version>/`.

The `?version=` parameter also selects the version.

The version links button opens a dialog with the **Branch**, **Release** and **Commit** links of the active version. The links come from the `branch`, `release` and `commit` fields of each `versionControl.versions` entry:

- empty groups are omitted, and with no links at all the button does not appear;
- long lists scroll inside the dialog;
- Tab, Shift+Tab and Enter move through the links, and Escape closes the dialog;
- each link opens in a new tab with `noopener noreferrer` and does not change the selected version.

The button's appearance is configured in `site.icons.versionLinks`.

## Authorized routes

An authorized route only appears to those who meet its requirements: an access key, roles or an external login. The configuration is in each version, in `gitpagedocs/docs/versions/<version>/config.json`, with the `auth` section at the top and an `authorization` field in each route:

```json
{ "auth": { "accessKeys": { "docs-key": "open-gitpagedocs-docs" }, "providers": [{ "type": "authjs", "enabled": true, "sessionEndpoint": "/api/auth/session" }, { "type": "jwt", "enabled": true, "tokenStorageKey": "git-page-docs:jwt-token" }] }, "routesMd": [{ "id": 6, "path": { "en": "gitpagedocs/docs/versions/0.0.22/en/md/authorized-routes.md" }, "authorization": { "accessKeyId": "docs-key", "requiredRoles": ["maintainer"], "requireExternalAuth": true, "allowedProviders": ["authjs", "jwt"] } }] }
```

| Key | Effect |
| --- | --- |
| `auth.accessKeys` | Key ids and the expected secret for each |
| `auth.rolesStorageKey` | `localStorage` key holding the initial list of roles |
| `auth.providers` | External providers: `authjs`, `clerk`, `firebase`, `jwt` |
| `authorization.enabled` | `false` opens the route even with other requirements |
| `authorization.accessKeyId` | Requires a key from `auth.accessKeys` |
| `authorization.requiredRoles` | Requires all listed roles |
| `authorization.requireExternalAuth` | Requires an authenticated external provider |
| `authorization.allowedProviders` | List of providers accepted on this route |

### Order of checks

The check stops at the first reason for denial:

1. Without `authorization`, or with `enabled: false`, the route is open.
2. With `accessKeyId`, the key must already have been unlocked.
3. With `requiredRoles`, the session must have **all** the listed roles. The comparison ignores case and leading and trailing spaces.
4. With `requireExternalAuth: true` or a non-empty `allowedProviders`, at least one provider enabled in `auth.providers` must be authenticated. If `allowedProviders` has items, one of those authenticated providers must be in the list.

The menu hides the routes the visitor cannot open. When a link of the cover opens a route with an access key that has not been unlocked yet, the browser asks for the key (label `authEnterAccessKeyFor`, "Enter access key for '{accessKeyId}':"). If the key is correct, the id is saved in `localStorage` under `git-page-docs:route-auth:keys:<site-name>` and the route opens. For any other denial, an alert shows the reason:

| Reason | Label in `langmenu` |
| --- | --- |
| missing access key | `authAccessDenied` |
| missing roles | `authMissingRoles` |
| provider not allowed on this route | `authProviderNotAllowed` |
| missing external authentication | `authExternalRequired` |

All four labels accept `{titleSuffix}`, which is replaced by the route title in parentheses.

### Where roles come from

The session roles are the union, in lowercase and without duplicates, of three sources:

- the JSON list stored in `localStorage` under `auth.rolesStorageKey` or, without that key, under `git-page-docs:route-auth:roles:<site-name>`;
- the `authRoles` URL parameter, for example `?authRoles=maintainer,editor`;
- the roles of the authenticated providers.

For providers, roles are read from the path given in `rolesClaimPath`. Without that field, or if the path is empty, the viewer looks in `roles`, `role`, `user.roles`, `user.role`, `app_metadata.roles`, `publicMetadata.roles` and `claims.roles`. The value can be a list or a text separated by commas or spaces.

`<site-name>` is `site.name` in lowercase, with spaces replaced by `-`.

### How each provider is recognized

| `type` | Considered authenticated when |
| --- | --- |
| `authjs` | A `GET` to `sessionEndpoint` (default `/api/auth/session`), with cookies, responds with `user`, `expires` or `authenticated: true` |
| `clerk` | `window.Clerk.user` exists; roles come from the user and from `sessionClaims` |
| `firebase` | `window.__GITPAGEDOCS_FIREBASE_USER__` exists, or there is a readable JWT token in `localStorage` under `tokenStorageKey` (default `git-page-docs:firebase-token`) |
| `jwt` | There is a token in `localStorage` under `tokenStorageKey` (default `git-page-docs:jwt-token`). With `sessionEndpoint`, the token is sent as `Authorization: <authHeaderPrefix> <token>` (default prefix `Bearer`) and the response must be successful. Without `sessionEndpoint`, it is enough for the token content to be decodable |

A provider with `enabled: false` never counts as authenticated. Routes the visitor cannot open are left out of the menu. On the example site, the video routes `id=8` to `id=10` are hidden until login, and `id=11` has no `authorization` and appears for everyone.

> All of this checking happens in the browser. Roles can come from the URL and from `localStorage`, and without `sessionEndpoint` the JWT token is only decoded, without verifying the signature. Use authorized routes to organize what each audience sees. For confidential content, use private hosting with server-side access control.

## Documentation password

The documentation password locks the whole site behind a screen that asks for a credential. It is created in the project with the CLI:

```bash
gitpagedocs password
```

The command works like this:

1. It needs a terminal and a site already written by `gitpagedocs`.
2. It asks for the password, with at least 4 characters, and the confirmation. If the two differ, nothing is changed.
3. It computes two keys from the password: `privateKey = SHA256(password)` and `publicKey = SHA256(privateKey)`.
4. It writes only the public key to `site.docsAccess`, in `config.json`.
5. It shows the private key only once, for you to keep. It also opens the documentation.

The password itself is never stored. The result in `config.json` looks like this:

```json
{ "site": { "docsAccess": { "enabled": true, "publicKey": "<sha256 of the private key>" } } }
```

### What the visitor sees

The lock is only active when `enabled` is `true` **and** `publicKey` is not empty. In all other cases, the documentation stays open.

With the lock active, the shell shows a full-screen modal dialog with a title, a description, a password field and the unlock button. The visitor can type the **password** or the **private key**. The `verifyDocAccess` function from `@gitpagedocs/tools/crypto/web` computes the SHA-256 of what was typed and, if needed, the SHA-256 of that result. It then compares it with the public key, in constant time. A wrong credential shows the error message, and the button is disabled while the field is empty.

The dialog texts come from the language files, as do those of the lock button:

- password dialog: title, description, field help text, unlock button and wrong-credential message (`docsAccessGateTitle`, `docsAccessGateDescription`, `docsAccessInputPlaceholder`, `docsAccessUnlockBtn`, `docsAccessWrongCredential`);
- lock button: tooltip, confirmation title and description, and confirm and cancel buttons (`docsAccessLockTooltip`, `docsAccessBlockPopupTitle`, `docsAccessBlockPopupDesc`, `docsAccessBlockConfirmBtn`, `docsAccessBlockCancelBtn`).

### Stored unlock and locking again

After unlocking, the browser stores in `localStorage`, under `git-page-docs:docs-access:<site-name>`, only the **public key**. The password and the private key are never stored. If the public key in `config.json` changes, for example because you ran `gitpagedocs password` again, the stored value is no longer valid and the password screen comes back.

With the lock active, the sidebar shows a lock button. It asks for confirmation and then deletes the stored unlock, returning to the password screen. Narration and the rest of the shell only work with the documentation unlocked.

To remove the protection, change `site.docsAccess.enabled` to `false` in `config.json`.

> The documentation password is a display lock done in the browser. The files of a public repository and the site's static files remain accessible to anyone who knows the address. For confidential content, use private hosting with server-side access control.
