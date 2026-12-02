# Simplest GitHub Pages blog

Write Markdown, push to GitHub, get a website. GitHub Pages builds the site for you using
Jekyll, and this repo stays deliberately tiny:

```
_config.yml     # site title + one-line theme
index.md        # homepage
talk1.md        # a talk
talk2.md        # another talk
analysis.md     # stats page
images/         # pictures used in the Markdown
README.md       # this file (excluded from the site)
```

There are **no layouts, no CSS, no Gemfile, and no front matter to maintain**. The only
config is a title and `theme: minima`, which is a theme GitHub Pages already has installed.

---

## Publish it

1. Create a repository on GitHub and push this folder to it.
2. In the repo: **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Select the **`main`** branch and **`/ (root)`**, then **Save**.

Your site will be live at:

- `https://<your-username>.github.io/<repo-name>/` for a normal project repo, or
- `https://<your-username>.github.io/` if the repo is named `<your-username>.github.io`.

Push from the command line:

```bash
git add .
git commit -m "Add conference notes"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Do **not** add a `.nojekyll` file. GitHub Pages needs Jekyll to turn the Markdown into HTML.

---

## Add a new page

Create a file such as `talk3.md` in the repo root and start it with a heading:

```markdown
# Talk 3 — My New Talk

Notes go here.
```

Then link to it from any page, using the `.md` filename:

```markdown
[Talk 3 — My New Talk](talk3.md)
```

GitHub Pages automatically changes that link to `talk3.html` for you. That's it — no config
changes, no list of pages to update.

The first `# Heading` in each file is used as the page title, and the theme automatically
lists every titled page in the top navigation. So a new page shows up in the menu too, with
zero extra work. You don't need any `---` front matter.

---

## Add an image

Put the file in `images/` and reference it with a relative path:

```markdown
![Short description of the image](images/my-photo.png)
```

All pages in this template live in the same folder, so the path is always `images/...`.
The example images are SVGs; PNG, JPG, and WebP work identically. Always include useful
alt text.

---

## Add links between pages

All pages are in the same folder, so a link is just the filename:

```markdown
[Talk 1](talk1.md)
[Analysis](analysis.md)
[Home](index.md)
```

See `index.md`, `talk1.md`, and `analysis.md` for working examples.

---

## Dark mode

The dark palette is defined in `assets/main.scss`, a tiny override of the theme's default
colors. It sets the background, text, link, and border colors, then re-imports minima. To
change the look, edit the hex values at the top of that file.

GitHub Pages uses minima 2.5.1, which has no built-in dark skin, so this override is what
turns the site dark. If you switch to a different theme later, delete `assets/main.scss`.

---

## Optional: local preview

You don't need this — GitHub builds the site for you. If you want to preview locally, install
Ruby and Bundler, then run `bundle exec jekyll serve` with the `github-pages` gem. For most
people, just pushing to GitHub is the simplest path.
