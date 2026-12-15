# AWMS showcase site

A one-page static site that presents AWMS (Academic Workload Management System)
to universities. The drawn product screens are HTML mock-ups
with fictional names and figures. The screenshots in `public/screens/` come
from the working app, with every faculty name and photo replaced by a fictional
one; never add a capture that shows a real person's name or photo.

## Develop

    npm install
    npm run dev       # http://localhost:5173

## Build and deploy

    npm run build     # static files in dist/

`dist/` is plain HTML and CSS with no server or third-party scripts, so it can
be hosted anywhere static files are served (GitHub Pages, U of T web hosting).

## Editing

- Content: `index.html`
- Brand colours, fonts and shared styles: `src/style.css`. Fonts (Inter, Source Serif 4, both OFL) are bundled from @fontsource, so the site makes no third-party requests.
- "Book a demo" buttons scroll to the contact section, which has the one
  `mailto:` link and the address shown beside it; change both together.
- Keep claims to what the app actually does, and keep mock-up data fictional.
- Screenshots: WebP at 1440 and 800 pixels wide (16:10) in `public/screens/`, with names and photos replaced before they are added.
