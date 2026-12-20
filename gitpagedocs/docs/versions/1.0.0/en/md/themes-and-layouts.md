# Themes, layouts and animated backgrounds

A **theme** defines the appearance of a Git Page Docs site: the color palette, the typography, the style of the components (header, footer, cards, buttons, selects) and, when present, an animated background. Each theme is described by a **layout**, which is a catalog entry with a complete JSON file, the *template*. The visitor switches themes through the theme selector. The site author chooses the default theme and can change the source of the layouts or adjust the backgrounds without writing JavaScript.

This page covers four topics:

- the theme catalog;
- where the viewer reads the layouts from;
- how the official catalog is written and generated with `pnpm run layouts:sync`;
- how to customize the animated backgrounds with `site.backgroundEffects`.

## The catalog of 254 themes

The official catalog has **254 themes**:

| Group | Count | Example ids |
| --- | --- | --- |
| Original themes | 64 | `aurora-dark`, `github-light`, `matrix-dark`, `vscode-dark`, `midnight-dark`, `sakura-light` |
| Standalone animated backgrounds (single mode) | 20 | `matrix-rain-dark` (Matrix Rain) |
| Families with parallax, in dark and light versions | 85 families (170 entries) | `aurora-borealis-dark` / `aurora-borealis-light`, `firefly-grove-dark` / `firefly-grove-light`, `ocean-depths-dark` / `ocean-depths-light` |

The 20 standalone themes and the 170 family entries add up to the **190 animated themes**. The last 40 families form the Horizon collection. Among the 25 families inspired by 2027 are Opaline Fog, Chrome Ripple, Mycelium Threads, Warm Clay and Velvet Spectrum.

The themes that already existed keep their palettes and components. Matrix Dark and Matrix Light, for example, remain unchanged; the **Matrix Rain** theme is the one that shows falling letters.

The particles use the browser's native Web Animations API, and the layer parallax uses Motion. No other dependency is loaded at runtime.

In all 254 themes, the text, links, secondary text and inline code in Markdown have a contrast of at least 4.5:1. Two tokens are computed from each layout's palette, without the theme needing to declare them:

- `--primary-foreground`: the text color on buttons in the primary color;
- `--color-scheme`: the light or dark scheme of native controls.

The full index, with the id, name, mode, pair and description of each layout, is in `gitpagelayouts/README.md`. Each layout has its own page in `gitpagelayouts/docs/<id>.md`, with colors, typography and the editable animated background.

### Light/dark pairs

A theme pairs with another when both catalog entries have:

- `supportsLightAndDarkModes: true`;
- the same `supportsLightAndDarkModesReference` (for example `aurora-1`, or `aurora-borealis` in the animated families);
- different `mode` values (`dark` and `light`).

The site's light/dark control switches modes within the pair: from `aurora-borealis-dark` to `aurora-borealis-light`, and back. Family ids end in `-dark` or `-light`. A standalone theme (`supportsLightAndDarkModes: false`) has a single mode and is never paired or automatically replaced.

In the animated families, both modes share the background composition and the deterministic seed. The light mode has its own palette and softer effects. Pointer parallax and scroll parallax are enabled in both modes.

## Choosing a site's theme

The default theme is set in `site.defaultTheme`, in `gitpagedocs/config.json`:

```json
{ "site": { "defaultTheme": "aurora-borealis-dark" } }
```

Any theme can be viewed on any Git Page Docs site through the `theme` URL parameter:

```text
https://vidigal-code.github.io/git-page-docs/Vidigal-code/git-page-docs/v/0.0.22/?lang=en&theme=aurora-dark
```

The `modetheme` parameter (`dark` or `light`) is the old way of requesting a mode; when both appear, `theme` takes precedence. The active theme always appears in the URL.

The browser stores the theme and mode in use in `localStorage`, even the ones that came from the address or from the default of the site. When the address does not say which theme to use, the initial theme is decided as follows:

1. If the address does not request a mode and the browser has a stored theme that still exists in the catalog, that theme is used.
2. Otherwise, the site's theme is used in the mode requested by the address. Without a mode in the address, the mode stored in the browser applies; without that, the mode configured on the site.

A change made in another tab is applied when the tab becomes visible again. If the browser blocks storage, nothing is stored and the address and the configuration continue to apply.

The repository search carries the chosen theme and mode to the destination documentation when the destination's catalog has that theme. If it doesn't, the destination's default theme and mode apply.

## Where the layouts come from

The CLI offers two layout strategies.

### Default mode: official layouts

The command below generates `gitpagedocs/config.json` with the official source enabled:

```bash
npx @gitpagedocs/cli
```

The layouts are read from the `gitpagelayouts/` folder of the official repository:

```text
https://github.com/Vidigal-code/git-page-docs/tree/main/gitpagelayouts
```

Use this mode to focus solely on writing the documentation.

### Local mode: layouts in your repository

The command below writes the layouts to the project root, next to `gitpagedocs/`:

```bash
npx @gitpagedocs/cli --layoutconfig
```

The result is this structure:

```text
gitpagelayouts/
  config.json
  templates/*.json
```

With `--layoutconfig`:

- `--layouts-dir <folder>` changes the folder name; the default is `gitpagelayouts`.
- The generated `gitpagedocs/config.json` points to that folder in `layoutsConfigPath` and `layoutsConfigPathTemplates`, so the viewer finds it directly, without searching.
- The official layout URLs are disabled.

Local mode offers the same 254 themes as the official catalog, including the 190 animated ones. Use it to create and maintain your own templates.

If you copy the `gitpagelayouts/` folder by hand instead of using `--layoutconfig`, set `site.layoutsConfigPathOfficial: false` and the corresponding local paths.

### Layout source keys

These keys live in `gitpagedocs/config.json` (or `config.js`, `.ts`, `.xml`, `.txt` or `.ini`):

| Key | Purpose |
| --- | --- |
| `layoutsConfigPathOfficial` | Enables (`true`) or disables (`false`) the official source |
| `layoutsConfigPathOfficialUrl` | Index used as the official source instead of the default |
| `layoutsConfigPathTemplatesOfficial` | Official templates folder |
| `layoutsConfigPath` | Local layouts index (`<folder>/config.json`) |
| `layoutsConfigPathTemplates` | Local templates folder (`<folder>/templates`) |

The layout source is resolved in this order:

- The project's own layouts come first: the folder indicated in `gitpagedocsconfig` or, failing that, `gitpagelayouts/`.
- With `layoutsConfigPathOfficial: true`, a project without its own layouts shows the official ones, or those from `layoutsConfigPathOfficialUrl`.
- With `layoutsConfigPathOfficial: false`, `layoutsConfigPath` is read before `gitpagelayouts/`. A project with neither of them is reported as having missing layouts.
- When a file of the project's layouts is missing or broken, none of them is used. The official layouts are displayed and a message reports the file name.

The development server and the build show the checkout's `gitpagelayouts/` before the official layouts. This way, a change to the catalog can be seen before it is published.

```mermaid
flowchart TD
  A[Viewer loads config.json] --> B{Does the project have its own layouts?<br/>folder of gitpagedocsconfig or gitpagelayouts/}
  B -- yes --> C{Is a file missing or broken?}
  C -- no --> D[Uses the layouts of the project]
  C -- yes --> E[Uses the official layouts<br/>and shows the name of the file]
  B -- no --> F{layoutsConfigPathOfficial}
  F -- true --> G[Uses the official ones or<br/>layoutsConfigPathOfficialUrl]
  F -- false --> H{Does layoutsConfigPath exist?}
  H -- yes --> D
  H -- no --> I[Layouts reported as missing]
```

When the official index carries the shared values, the palette rules and the `overrides`, the viewer builds each template from that single `config.json`, without requesting one file per layout. The files in `templates/` still exist for already published viewers and for anyone who copies a template to modify it.

## What a template contains

Each `templates/<id>.json` is a complete theme, with the keys always in the same order:

| Key | Content |
| --- | --- |
| `id`, `name`, `author`, `version`, `mode`, `supportsLightAndDarkModes` | Layout identity |
| `colors` | `background`, `primary`, `secondary`, `text`, `textSecondary`, `cardBackground`, `cardBorder`, `error`, `success` |
| `typography` | `fontFamily` and `fontSize` (`small`, `base`, `medium`, `large`, `xlarge`) |
| `components` | `header`, `footer`, `card`, `button`, `select`, `checkbox` |
| `animations` | `enableTypingEffect`, `enableGlow`, `transitionDuration` |
| `backgroundEffects` | Optional, at the template root: the animated background (see below) |

The animated background lives in `backgroundEffects` at the template root, not inside `animations`. Older viewers without background support keep using the template's normal colors and components.

For example, the palette of `aurora-dark` is this:

```json
{ "background": "#070A14", "primary": "#7C3AED", "secondary": "#22D3EE", "text": "#E5E7EB", "textSecondary": "#B8C3D6", "cardBackground": "#101726", "cardBorder": "#334155", "error": "#FB7185", "success": "#34D399" }
```

## Writing the official catalog: `gitpagelayouts/source/`

This section is for those who maintain the catalog in this repository. All the configuration of the official layouts lives in `gitpagelayouts/source/`, split into small files:

| File | Content |
| --- | --- |
| `source/config.json` | Lists the other files in `extends` and holds `fallbackLayoutIds`, the minimal fallback selection |
| `source/base.json` | Shared values (`shared`), per-mode defaults (`modes`) and palette rules (`derived`) |
| `source/layouts/<family>.json` | The layouts of a theme family: catalog metadata, colors and optional `overrides` |

To add a family, create its file and include it in `extends` of `source/config.json`, at the position it should occupy in the catalog.

### How a template is built

Each template is built from layers, in this order of precedence (the last one wins):

```text
shared  <  modes[<mode>]  <  derived  <  overrides
```

The `derived` rules and the `overrides` strings can reference colors from the layout's palette:

- `{primary}` inserts `colors.primary`;
- `{primary|0.5}` inserts the same color as `rgba(...)` with 0.5 transparency.

A token that does not exist in the palette stops the generation with an error.

### `extends`: a layout based on another

A layout does not repeat what another already changes. It references the other by id in `extends`: first the referenced layout's `overrides` apply, then its own. The merge rules are these:

- groups (objects) are merged key by key;
- in lists whose items have an `id`, such as `layers`, an item is merged with the item that has the same `id`, and an item with a new `id` is appended;
- any other value is replaced.

This way, a family's light layout can reference the dark one and write only the opacity of each layer. The background is drawn with the light palette's colors. Sketch of such an entry (`<family>` and `<layer>` are placeholders):

```json
{ "id": "<family>-light", "mode": "light", "extends": "<family>-dark", "supportsLightAndDarkModes": true, "supportsLightAndDarkModesReference": "<family>", "colors": { "primary": "…", "secondary": "…" }, "overrides": { "backgroundEffects": { "layers": [{ "id": "<layer>", "opacity": 0.18 }] } } }
```

Generation stops with an error in these cases:

- `extends` is not a string;
- the referenced layout does not exist in the catalog;
- the `extends` chain loops back to the layout itself;
- the `mode` does not exist in `modes`.

## Generating with `pnpm run layouts:sync`

After editing any file in `gitpagelayouts/source/`, run at the monorepo root:

```bash
pnpm run layouts:sync
```

The script (`tools/gen-gitpagelayouts.mjs`) performs four steps and logs each one to the terminal:

1. **Merges** the files in `source/` into `gitpagelayouts/config.json`, the index every site reads. Groups and lists that fit on a 120-character line stay on a single line. A layout that extends another stays in the index as written.
2. **Expands** each layout into `gitpagelayouts/templates/<id>.json`, in the full template format, which has not changed.
3. **Compiles** the themes that have an animated background into `cli/data/animated-layouts.mjs`. This way, the CLI's local generation offers the same palettes and backgrounds without reading files from outside the package. Do not edit this file directly.
4. **Documents** each layout in `gitpagelayouts/docs/<id>.md`, removes pages of layouts that no longer exist and rewrites `gitpagelayouts/README.md`.

```mermaid
flowchart LR
  S1[source/config.json] --> J[layouts:sync]
  S2[source/base.json] --> J
  S3[source/layouts/&lt;family&gt;.json] --> J
  J --> I[gitpagelayouts/config.json]
  J --> T[gitpagelayouts/templates/&lt;id&gt;.json]
  J --> D[gitpagelayouts/docs/&lt;id&gt;.md + README.md]
  J --> C[cli/data/animated-layouts.mjs]
  I --> V[Viewer: official catalog]
  T --> V
  C --> L[CLI: --layoutconfig]
```

An existing theme never gains animation implicitly: only a layout whose `overrides.backgroundEffects`, its own or inherited through `extends`, defines one has a background.

## Animated backgrounds: `site.backgroundEffects`

Backgrounds are configured in JSON only. A theme's template defines its background in `backgroundEffects`. In `gitpagedocs/config.json`, `site.backgroundEffects` controls all backgrounds and adjusts specific themes. Full example:

```json
{
  "site": {
    "defaultTheme": "matrix-rain-dark",
    "backgroundEffects": {
      "enabled": true,
      "overrides": { "animation": { "speed": 0.6 }, "parallax": { "enabled": false }, "accessibility": { "showPauseButton": true } },
      "themes": {
        "matrix-rain-dark": {
          "layers": [{ "id": "code", "kind": "matrix", "count": 12, "colors": ["#4ADE80", "#BEF264"], "opacity": 0.22, "size": { "min": 13, "max": 17 }, "duration": { "min": 20, "max": 36 }, "travel": { "x": 0, "y": 115 }, "characters": "0123456789ABCDEF", "rows": 16, "seed": 1049 }]
        }
      }
    },
    "icons": {
      "backgroundAnimationPause": { "reactIcon": true, "tag": "FiPause", "size": "22px", "colorDark": "currentColor", "colorLight": "currentColor" },
      "backgroundAnimationResume": { "reactIcon": true, "tag": "FiPlay", "size": "22px", "colorDark": "currentColor", "colorLight": "currentColor" }
    }
  }
}
```

In this example:

- Matrix Rain's original grid and letters are replaced by a single custom character layer;
- the other themes keep their layers and receive only the global speed and parallax adjustments.

### Precedence

A theme's background is resolved in three stages, and the last one wins:

```text
template (backgroundEffects)  →  site.backgroundEffects.overrides  →  site.backgroundEffects.themes[themeId]
```

Nested objects are merged. **`layers` replaces the entire array**, so include every layer you want to keep.

An adjustment in `themes` applies to an exact id. If both variants of a family need the same adjustment, configure both ids, such as `aurora-borealis-dark` and `aurora-borealis-light`.

### Enabling, disabling and making static

| Goal | Configuration |
| --- | --- |
| Disable all backgrounds | `site.backgroundEffects.enabled: false` (a theme's `enabled: true` does not override this key) |
| Disable a theme's background | `themes[themeId].enabled: false` |
| Still background | `animation.enabled: false` and `parallax.enabled: false` |
| Slower movement | Lower `animation.speed` (it is a multiplier) |
| Remove a layer | `count: 0` on the layer |

A theme without `backgroundEffects` remains static. To give it a background, provide an enabled background with valid layers in these keys.

### Density on narrow screens

`performance.mode` accepts `auto` or `full` and follows the same precedence as the other keys.

**`auto`** is the presets' default. The entire background shares a limit of visible particles: **8** at widths from 768 CSS pixels and **4** below 768. Before that, the count of each layer is divided by 2 (by 4 below 768). Every non-empty layer keeps at least one particle; with more layers than the limit, this minimum prevails. The remainder is distributed deterministically according to each layer's count.

**`full`** shows all configured particles.

An explicit `layers` without a performance mode keeps the counts with `full`. That is why the 12-character Matrix layer in the example appears complete. For custom layers to adapt as well, choose `auto` explicitly:

```json
{ "site": { "backgroundEffects": { "overrides": { "performance": { "mode": "auto" } } } } }
```

The performance mode does not change colors, shapes, trajectories, blur and glow, speed or seed.

Particles omitted by `auto` stay mounted but hidden. A particle's native animation is only created when it first appears. When the window is resized, already created animations are paused and preserve their phase.

Pointer, scroll and resize events share at most one pending update per animation frame. Without events, there is no continuous polling loop. Scroll displacement is limited to half the window height.

The option does not guarantee a frame rate on every device. Test animation and scrolling at the intended screen width.

### Pause, reduced motion and hidden tab

The pause/resume button sits next to the navigation lock in the documentation menu, including in the collapsed sidebar and the mobile menu. On search pages, it sits in the header. A manual pause keeps applying when menus are opened or closed and when the theme is changed, until the visitor chooses Resume or reloads the page.

The button appears only when all of these conditions hold:

- `accessibility.showPauseButton` is enabled. The default is `true`, explicit in all animated presets.
- The background has animation or parallax enabled.
- The system does not request reduced motion.

`site.backgroundEffects.overrides.accessibility.showPauseButton: false` hides only the button and does not stop the animation. To disable the effect, use `site.backgroundEffects.enabled: false`.

The reduced motion preference applies even with animation enabled in the JSON. `accessibility.reducedMotion` decides what happens in that case:

- `static` keeps the composition still;
- `hide` hides the background.

When the tab is hidden, the background also stops.

The button's icons come from `site.icons.backgroundAnimationPause` (default `FiPause`) and `site.icons.backgroundAnimationResume` (default `FiPlay`). Each accepts `reactIcon`, `tag`, `size`, `colorDark` and `colorLight`. The defaults are an icon, `22px` and `currentColor`. With `reactIcon: false`, the localized action text appears, and the accessible name is kept.

### Background and layer fields

| Field | Meaning and accepted range |
| --- | --- |
| `enabled`, `surface`, `opacity` | Enables the background; CSS color or gradient of the surface; overall opacity from 0 to 1 |
| `animation.enabled`, `animation.speed` | Automatic movement; speed multiplier from 0.05 to 4 |
| `performance.mode` | `auto` adapts density to screen width; `full` shows all particles |
| `parallax.enabled` | Depth from pointer and scroll, independent of automatic movement |
| `parallax.pointer`, `parallax.scroll` | Pointer displacement from 0 to 80 px; scroll ratio from 0 to 0.3 |
| `accessibility.reducedMotion` | `static` or `hide` |
| `accessibility.showPauseButton` | Shows the pause/resume button |
| `layers[].id`, `kind` | Unique layer id; type `stars`, `streaks`, `matrix`, `orbs`, `grid` or `waves` |
| `count`, `colors`, `opacity` | 0 to 80 elements; up to 8 CSS colors; layer opacity from 0 to 1 |
| `size.min/max`, `duration.min/max` | Size in px (0.5 to 800); duration in seconds (2 to 120) |
| `travel.x/y`, `position.x/y` | Travel in vw/vh (−200 to 200); initial offset in percent (−100 to 100) |
| `blur`, `glow`, `rotation`, `depth` | Blur and glow from 0 to 80 px; rotation from −360 to 360 degrees; parallax depth from 0 to 2 |
| `length` | Length of the trails (`streaks`) from 1 to 500 px |
| `characters`, `rows` | Alphabet of the `matrix` layer; 1 to 48 characters per column |
| `seed` | Integer from 0 to 2147483647, to repeat the same particle distribution |

The layer types behave as follows:

- `stars`, `streaks` and `matrix` cross the screen along the `travel` path;
- `orbs`, `grid` and `waves` oscillate around their initial position.

### Limits and validation

- At most **8 layers** and **200 configured elements** are used.
- Invalid types or ids and duplicate ids are ignored.
- Finite numbers out of range are clamped to the nearest bound, and invalid numbers use the default.
- Inverted `min`/`max` ranges are reordered.
- Counts, `rows` and seeds are converted to integers.
- Text fields have leading and trailing spaces trimmed and are limited to 2048 characters.
- Colors accept CSS values such as hexadecimal, `rgb(...)` or `var(--primary)`. A missing or empty list uses `var(--primary)` and `var(--secondary)`, which follow the active palette.
- An enabled background needs at least one valid layer. When `animation` or `parallax` are omitted in that background, they are enabled.

On modest devices, prefer smaller counts, less blur and slower movement. Keep text and controls readable over the background and keep the pause button available on backgrounds that move continuously.

## Compatibility

- Old configurations and the 174 themes published before the new presets keep working.
- The official catalog and `npx @gitpagedocs/cli --layoutconfig` expose the same 254 themes.
- The format of the templates in `templates/` did not change with the catalog split into `source/`.
- In the CLI, the fallback selection consists of `aurora-dark` and `aurora-light`.
