# Simplest GitHub Pages blog

Write Markdown, push to GitHub, get a website. GitHub Pages builds the site for you using
Jekyll, and this repo stays deliberately tiny:

```
_config.yml          # site title, author + one-line theme
index.md             # homepage
*.md                 # one page per talk
_includes/           # header (site name + author) and head (cache-busted CSS)
assets/main.scss     # light palette and heading hierarchy
images/              # pictures used in the Markdown
README.md            # this file (excluded from the site)
```

There are **no custom page layouts and no Gemfile**. The only customisations are the theme
config, the small includes, and the colour palette in `assets/main.scss`.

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

Create a file such as `talk3.md` in the repo root and start it with a title in the front
matter, then use `##` for the main sections:

```markdown
---
title: "Day 4: My New Talk"
---

## Intro

A short summary of the talk.

## Talk Summary

The generated summary goes here.

## Suggested Learnings (Dom)

- **Learning name.** What to take away.
```

The front matter title is rendered once by the theme. Do not also add a `#` heading at the
top of the file, or the title will appear twice.

Then link to it from any page, using the `.md` filename:

```markdown
[Day 4: My New Talk](talk3.md)
```

GitHub Pages automatically changes that link to `talk3.html` for you. The header shows only
the site name and author, so add new talks to `index.md` to make them easy to find.

---

## Add an image

Each talk has its own folder under `images/`, for example `images/human-preference/`. Put
the image there and reference it from the matching Markdown page:

```markdown
![Short description of the image](images/human-preference/my-photo.png)
```

All pages live in the repo root, so always start the path with `images/`.

All pages in this template live in the same folder, so the path is always `images/...`.
The example images are SVGs; PNG, JPG, and WebP work identically. Always include useful
alt text.

---

## Add links between pages

All pages are in the same folder, so a link is just the filename:

```markdown
[Human Preference](human-preference.md)
[Home](index.md)
```

See `index.md` and any of the talk pages for working examples.

---

## Theme and colours

The palette and heading hierarchy are defined in `assets/main.scss`, a small override of the
theme's defaults. The main title is dark, section titles are navy blue with a subtle rule,
subtitles are bold dark grey, and body text is dark grey on white. To change the look, edit
the values at the top of that file.

GitHub Pages uses minima 2.5.1. If you switch to a different theme later, delete
`assets/main.scss`.

---

## Optional: local preview

You don't need this — GitHub builds the site for you. If you want to preview locally, install
Ruby and Bundler, then run `bundle exec jekyll serve` with the `github-pages` gem. For most
people, just pushing to GitHub is the simplest path.
