# IFRC CRRA prototype

A clickable desktop prototype (plain HTML, CSS and JavaScript), hosted on GitHub Pages.

## Structure

```
index.html        page markup
css/style.css     styles and embedded fonts
js/script.js      app logic and sample data
```

## Deploy

Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
Branch: **main**, folder **/ (root)** → Save.

The site appears at `https://<username>.github.io/<repo-name>/` within a minute or two
and updates each time you push to `main`.

## Notes

- Designed for a 1440px-wide desktop screen.
- Drafts and submitted requests are saved in the viewer's own browser (localStorage), so each visitor sees their own data.
