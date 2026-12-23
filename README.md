# Dudu Technology

Static website for Dudu Technology. GitHub Pages is configured at
https://ajemalencho8.github.io/Dudu-Technology-Web/. The workflow in
`.github/workflows/pages.yml` deploys the site whenever changes are pushed to
`main`.

The page has no build step or external runtime dependencies. Its inquiry and
hardware request forms are still preview-only: set `CONFIG.endpoint` in
`index.html` to an HTTPS form service that accepts the page's JSON POST requests
before relying on them to deliver inquiries. The Admin CMS is a browser-local
prototype, not a server-backed publishing system.
