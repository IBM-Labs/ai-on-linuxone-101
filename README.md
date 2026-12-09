# AI on LinuxONE 101

Source for the **AI on LinuxONE 101** site, built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Its design matches [AI on IBM Z 101](https://ibm.github.io/ai-on-z-101/).

Live site: <https://ibm-labs.github.io/ai-on-linuxone-101/>

## Where things are

| Path | What it is |
|---|---|
| `docs/**/*.md` | Page content, one Markdown file per page |
| `mkdocs.yml` | Site settings and the top menu (`nav:`) |
| `docs/stylesheets/ibm-theme.css` | IBM Carbon look, shared with AI on IBM Z 101 |
| `overrides/partials/tabs.html` | Dropdown menus in the top bar |
| `docs/javascripts/open-accordion.js` | Opens a product's accordion when a link points to it |
| `.github/workflows/deploy.yml` | Builds and publishes the site on every push to `main` |

## Editing content

- **Edit a page:** change its `.md` file under `docs/`.
- **Add a page:** create the `.md` file, then add it to `nav:` in `mkdocs.yml`. A page that isn't in `nav:` gets built but doesn't appear in the menu.
- **Link to another page:** use a relative path to the `.md` file, for example `[AI Platforms](../products-tools/ai-platforms.md#rhoai)`. Never link to `.html`.
- **Keep anchors stable:** product sections carry ids such as `<div id="rhoai"></div>`. Other pages link to these ids, so don't rename them.
- **Indentation:** anything nested under a list item or a `??? note` block is indented 4 spaces.
- **Images:** put an image next to the page that uses it and link to it with a relative path.
- **Don't edit `mkdocs.yml` below `## DO NOT CHANGE BELOW THIS LINE`** without a reason. It is kept identical to AI on IBM Z 101.

## Previewing locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install mkdocs==1.6.1 mkdocs-material==9.7.7 pymdown-extensions==12.2
mkdocs serve
```

Then open <http://127.0.0.1:8000/ai-on-linuxone-101/>.

## Publishing

Open a pull request into `main`. When it's merged, GitHub Actions builds the site and publishes it to GitHub Pages. Never commit `site/`: it's build output, and it's in `.gitignore`.

This repo uses the [DCO](https://developercertificate.org/), so sign off every commit with `git commit -s`.

## License

[Apache 2.0](LICENSE)
