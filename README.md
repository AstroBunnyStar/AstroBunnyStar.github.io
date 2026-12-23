# astrobunnystar.github.io

my portfolio page, live at <https://astrobunnystar.github.io/>.

it's one hand-written html file and one css file. no framework, no build step, no dependencies and no javascript. just text, links and a little 88x31 badge. i also left it open so you can use it as a template for your own site. go for it! :D

## files

- `index.html`: all the text, links, project list, inline 88x31 badge and favicon
- `style.css`: the whole look. the colors live in `:root` at the top
- `README.md`: this file

## editing it

- **text and links:** edit `index.html` directly. each project is one `<li>` inside a `<section class="group">`. copy a block to add a project. the numbers count up on their own.
- **project entry:** repo name in `<p class="repo-name">`, one plain sentence in `<p class="desc">`, then a `repo →` link. add a `live →` link only when the project has a live page.
- **colors and fonts:** change the variables at the top of `style.css`.
- **last updated date:** change the `<time>` line in the footer.
- **badge:** inline svg inside `<a class="badge">` in `index.html`.

## publish

github pages serves the root of `main`, so a push updates the site in about a minute:

```sh
git add index.html style.css README.md
git commit -m "update the site"
git push origin main
```

then open <https://astrobunnystar.github.io/> to check it. you can also open `index.html` in a browser to preview it locally.

## credits

made by Lunamix_ (AstroBunnyStar). fonts are system monospace and Georgia.
