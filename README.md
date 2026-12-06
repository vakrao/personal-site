# Varun K. Rao — personal website

A self-contained Hugo website with an independent Bear Blog-inspired theme. No JavaScript, external fonts, npm, or theme submodule is required. Hugo 0.147.9 is the version targeted by the deployment workflow (minimum intended version 0.128.0).

## Run locally

Install Hugo from https://gohugo.io/installation/ and run these commands in this directory:

```sh
hugo server -D
```

Open http://localhost:1313/. `-D` shows the included editorial drafts. Run `hugo server` to see the public version, or `hugo --minify` to generate `public/` for deployment.

## Before publishing

- Replace `baseURL` in `hugo.toml` with the deployed site URL (including trailing slash). GitHub Actions supplies the Pages URL automatically.
- Review the biography, research overview and abbreviated CV. The CV is an HTML overview, not a full official CV or downloadable PDF. Add your actual CV if desired.
- The three initial posts are editorial drafts based on prior writing themes; revise them and set `draft: false` only when you approve their wording. Dates are draft working dates, not verified publication dates; replace with the date you publish.
- Add optional `email` and `scholar` under `[params]` in `hugo.toml` to enable footer links. No addresses or profile IDs were invented.
- Check the selected publications in `data/publications.yaml` and add any omitted publications.

## Publish with GitHub Pages

Create a repository, copy these files to its root (including hidden `.github`), push to the `main` branch, and set Settings → Pages → Source to **GitHub Actions**. A workflow is included; the deployment runs on push or via Actions → Run workflow. GitHub must permit Pages for the repository. If using a custom domain, configure it in Pages and in `hugo.toml`.

## Editing

- Home: `content/_index.md`
- Research, publications introduction and CV: `content/*.md`
- Publication records: `data/publications.yaml` (displayed on the publications page).
- Writing: `hugo new content writing/my-essay.md`
- Notes: `hugo new content notes/my-note.md`
- CSS: `themes/bear-academic/static/css/site.css`
- Templates: `themes/bear-academic/layouts/`

The theme is original and inspired by Bear Blog and Hugo Bear Blog (https://github.com/janraasch/hugo-bearblog); it is not a copy or distribution of the upstream theme. The original theme could not be downloaded in the creation environment. Hugo itself was not installed there; the separate offline preview was rendered from the same Markdown, YAML, and CSS and checked in Chromium. Run `hugo --minify` locally or in GitHub Actions to verify the actual Hugo build before publishing.

## Accessibility-focused revision

The layout uses scalable system typography, high-contrast light and dark palettes, underlined links, visible keyboard focus, explicit Home navigation, a skip link and large navigation targets. A separate HTML preview includes the editorial drafts; Hugo production builds continue to omit them. This revision is not a formal accessibility certification.

## Add your portrait

Save your photograph as `assets/images/portrait.jpg` (JPEG, ideally a 4:5 crop and at least 480 pixels wide). Hugo automatically resizes it and displays it on the right of the homepage introduction, or above the text on small screens. Without the photograph, the layout stays text-only. Set `portraitAlt` under `[params]` in `hugo.toml` if you want a different text alternative.

## Warm appearance
The design uses an ivory background, warm charcoal text, terracotta links and system serif headings, with a dark equivalent. The home page keeps the optional portrait. No additional dependencies are required.
