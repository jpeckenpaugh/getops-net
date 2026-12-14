# getops-net

Directory landing page for [getops.net](https://getops.net/) — enterprise
reference implementations for the model lifecycle and the tool lifecycle.

## Local preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>.

The site is plain HTML and CSS with no build step, JavaScript, or analytics.
The Archivo variable font is self-hosted from `assets/fonts/` (SIL Open Font
License; see `assets/fonts/OFL.txt`). It respects `prefers-color-scheme` and `prefers-reduced-motion`.

## Files

- `index.html` — landing page
- `assets/site.css` — layout and theme
- `assets/favicon.svg` — favicon
- `git_inventory.md` — public repo inventory
- `candidates.md` — migration candidates by relevance tier
