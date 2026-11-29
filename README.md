# Researcher's Field Handbook: website source

This folder is the complete source of the Researcher's Field Handbook website: the Handbook, the Statistical Decision Guide and the Research Project Workbook. It is built with [Quarto](https://quarto.org) and can be hosted for free on GitHub Pages.

## What is in the folder

| Path | What it is |
| --- | --- |
| `index.qmd` | Home page |
| `handbook/` | One page per chapter, case study, reference list and back-matter section |
| `workbook/` | The 14 workbook sections as web pages |
| `decision-guide.qmd` and `decision-guide/app.html` | The interactive Statistical Decision Guide |
| `downloads/` | Word and Excel files (workbook, workbook tables, full handbook) |
| `images/` | The 28 handbook diagrams and the workbook DAG template |
| `about.qmd`, `downloads.qmd` | About (citation, licence, disclaimer) and downloads pages |
| `_quarto.yml` | Site settings: title, menus, sidebars, theme |
| `theme.scss`, `styles.css` | Colours, fonts and layout tweaks |
| `.github/workflows/publish.yml` | Builds and publishes the site every time you push to GitHub |
| `CITATION.cff`, `LICENSE.md` | How to cite, and the licences (CC BY 4.0 for content, MIT for code) |

Pages are written in Markdown (`.qmd` files). To change a page, edit its file: no programming is needed.

## Repository and web address

- Repository: <https://github.com/Muhammed-Imran/My-book>
- Website (after the first build): <https://muhammed-imran.github.io/My-book/>

These addresses are already set in `_quarto.yml`, `about.qmd`, `CITATION.cff` and in the links inside the two Word files in `downloads/`. If you rename the repository or add a custom domain, update them there.

Before you publish, also check `about.qmd` (editors, reviewers, how to cite) and `CITATION.cff` (authors, affiliations, release date).

## Publish on GitHub Pages (about 15 minutes, free)

1. **Create a GitHub account** at <https://github.com> if you do not have one.
2. **Use your repository** [Muhammed-Imran/My-book](https://github.com/Muhammed-Imran/My-book). Make sure it is **Public** (Settings → General → Danger Zone → Change visibility). If it already has a README, the one in this folder will replace it.
3. **Upload the files.** On the new repository page, choose **uploading an existing file**, drag in everything inside this folder (including the hidden `.github` folder and `.gitignore`), and click **Commit changes**.
   - Tip: on a Mac press Cmd+Shift+. in Finder to show hidden files; on Windows tick "Hidden items" in File Explorer's View menu. Or use [GitHub Desktop](https://desktop.github.com), which handles hidden files for you.
4. **Turn on Pages.** In the repository go to **Settings → Pages**, and under **Build and deployment → Source** choose **GitHub Actions**.
5. **Wait for the first build.** Open the **Actions** tab. The "Build and publish the site" job takes 2–4 minutes. When it shows a green tick, the site is live at <https://muhammed-imran.github.io/My-book/>.

From then on, every change you commit (on the website or from your computer) rebuilds and republishes the site automatically.

### Use your own domain (optional)

In **Settings → Pages → Custom domain**, enter a domain you own (for example `fieldhandbook.org`) and follow GitHub's instructions to add a DNS record with your domain provider. Then update `site-url` in `_quarto.yml`.

### Alternative: Netlify

If you prefer Netlify: create a free account, choose **Add new site → Import an existing project**, pick the GitHub repository, set the build command to `quarto render` and the publish directory to `_site`. Netlify needs the [Quarto build plugin](https://github.com/quarto-dev/netlify-plugin-quarto) or a pre-rendered `_site` folder.

## Preview on your own computer (optional)

1. Install Quarto from <https://quarto.org/docs/get-started/>.
2. Open a terminal in this folder and run `quarto preview`. A browser window opens and refreshes each time you save a file.
3. `quarto render` builds the full site into `_site/` (this folder is not uploaded; GitHub builds its own).

## Common edits

| To… | Do this |
| --- | --- |
| Fix a typo or update a chapter | Edit the page's `.qmd` file in `handbook/` (on GitHub: open the file, click the pencil icon, commit) |
| Add a page | Create a new `.qmd` file and add it to the right `sidebar` list in `_quarto.yml` |
| Change colours or fonts | Edit `theme.scss` |
| Replace a diagram | Replace the PNG in `images/` with a new file of the same name |
| Update a download | Replace the file in `downloads/` with a new file of the same name |
| Add a method to the Decision Guide | Edit `decision-guide/app.html`: add an entry to the `M` list (method sheets) and point an option in the `T` list (questions) to it |

## Before a public launch

- Ask one or two statisticians to review the methods, and run every Stata example in Stata (user-written commands are marked †).
- Add reviewers to `about.qmd`.
- Create a release on GitHub (for example `v1.0`) and connect the repository to [Zenodo](https://zenodo.org) to get a DOI for each release; add the DOI to `about.qmd` and `CITATION.cff`.
- Plan a yearly review: reporting guidelines, decision thresholds and Stata versions change.

## Notes on this version

- The handbook text was exported from the living document; diagrams are high-resolution images of the original drawings. To change a diagram, edit it in the source document and export it again, or redraw it with any tool.
- Chapter references such as "Ch 9" and "IV.1" are linked automatically to the right page.
- The site uses Google Fonts (Source Sans 3 for the site, Schibsted Grotesk for the Decision Guide). To avoid any third-party requests, remove the `@import` line in `theme.scss` and the font `<link>` in `decision-guide/app.html`; system fonts will be used instead.
