# Content of the documentation site

Everything the [published site](https://vidigal-code.github.io/git-page-docs-example/docs/) shows is in this folder.

| Path | What it holds |
| --- | --- |
| `config.json` | Settings of the site (name, theme, icons, languages) and `versionControl.versions`, the list of versions |
| `langs/pt.json`, `langs/en.json`, `langs/es.json` | Texts of the interface |
| `icon.svg` | Icon of the site |
| `docs/versions/1.0.0/config.json` | Title, description and file of each page, per language, and the menu |
| `docs/versions/1.0.0/pt/md/`, `docs/versions/1.0.0/en/md/` | The pages, with the same file names in both languages |
| `docs/versions/0.0.32/`, `docs/versions/0.0.24/`, `docs/versions/0.0.21/`, `docs/versions/0.0.17/`, `docs/versions/0.0.8/` | Earlier editions, kept for the version selector |

## Change a page

Edit the Markdown file in `pt/md/` and the one of the same name in `en/md/`. Keep the names of the files: the menu, the addresses and the links of readers point to them.

## Add a page

1. Write the page in `pt/md/` and `en/md/`, with the same file name.
2. In `docs/versions/1.0.0/config.json`, add a route to `routesMd`, with an `id` of its own and the title, the description and the path in each language.
3. Add an item to `menusHeaderMd` in the same file. Its `pathClick` is the path of the page.

## Check before publishing

```bash
npx @gitpagedocs/cli doctor
```

It tells whether the site can be shown. Then push to `main`: the workflow publishes the result.
