# rysight.com

A static copy of https://rysight.com/, taken from the live site on December 23, 2026.

## View it on your computer

```
python3 -m http.server 8000
```

Then open http://localhost:8000/. All links between pages are relative, so the
site also works from a subfolder, such as a GitHub Pages address.

## What is here

- Every public page, at the same path as on the live site (for example `projects/index.html`)
- `wp-content/` and `wp-includes/`: images, video, fonts, styles and scripts

## What a static copy does not include

The live site runs on WordPress. This copy holds what visitors see, not the
WordPress database, theme source, plugins' PHP code or drafts. These features need the
WordPress server and do not work on their own here:

- Contact form
- Site search and blog comments
- RyBot chat (its button icon also loads from rysight.com)

The pages still load Google Fonts, Google Analytics and other tracking scripts,
so visits to a published copy may be counted in the live site's statistics.
