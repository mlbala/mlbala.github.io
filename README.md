# mlbala.github.io

Personal portfolio of Balakrishnan Ayyasamy, Senior AI Engineer (agentic AI and RAG).

Live at **https://mlbala.github.io**

## What's here

```
index.html                 the whole site: markup, styles and a small script
assets/favicon.svg         browser tab icon
assets/og-image.png        preview image shown when the link is shared on LinkedIn
assets/fonts/              self-hosted Schibsted Grotesk and Newsreader (SIL OFL)
.nojekyll                  tells GitHub Pages to serve the files as they are
```

No build step and no dependencies. Edit `index.html`, commit, push, and GitHub Pages republishes in a minute or two.

## Editing

- **Hero citations:** the numbered buttons in the intro paragraph map to the `sources` object near the bottom of `index.html`. Each source has a title, an exact quote, a note and a link.
- **Projects:** each featured project is one `<li>` inside `<ul class="projects">`. Smaller ones live in the "More on GitHub" list below it.
- **Experience:** one `<li>` per role inside `<ol class="roles">`.
- **Colors:** CSS variables at the top of the `<style>` block; the dark theme follows the visitor's system setting.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Open it through a local server rather than double-clicking the file, so the fonts load.
