# AstroBunnyStar.github.io

Personal portfolio for AstroBunnyStar (Lunamix_, in-game `th3enforcer`), live at
<https://astrobunnystar.github.io/>.

It is one hand-written static page: no framework, no build step, no dependencies,
and no JavaScript. GitHub Pages serves the files in the root of `main`, so a push
to `main` updates the live site in about a minute.

## Files

- `index.html` — all page text, the project list, the inline 88×31 badge and the favicon.
- `style.css` — the whole look. The palette lives in `:root` at the top.
- `README.md` — this note.

## How to edit

- **Text or links:** edit `index.html` directly. Each project is one `<li>` block
  inside a `<section class="group">`. Copy a block to add a project. The index
  numbers count up by themselves.
- **Project entry:** repo name in `<p class="repo-name">`, one plain sentence in
  `<p class="desc">`, and a `repo →` link to the GitHub repo. Add a `live →` link
  only when the project has a live page. Use the bits from the repo's README.
- **Colors and fonts:** edit the variables at the top of `style.css`.
- **Last updated date:** change the `<time>` line in the footer.
- **Badge:** the 88×31 badge is an inline SVG inside `<a class="badge">` in
  `index.html`. Change its text there.

## Publish

```sh
git add index.html style.css README.md
git commit -m "Update the site"
git push origin main
```

Then open <https://astrobunnystar.github.io/> to check it.

## Local preview

Open `index.html` in a browser, or run a small static server in this folder.

## Credits

Made by Lunamix_ (AstroBunnyStar). Fonts are system monospace and Georgia.
