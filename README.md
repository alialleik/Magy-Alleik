# Magy Alleik website

Code-only snapshot of the wedding portfolio and consultation design. It uses placeholders rather than wedding photography or logo files. The sample consultation form does not send, store, or book anything.

## Run locally

Run `python -m http.server 8000 --directory site`, then open `http://localhost:8000/`.

## Cloudflare Pages (when ready)

In Cloudflare Pages, import this repository. Set the production branch to `main`, use no framework preset or build command, and set the output directory to `site`. No deployment, DNS, or secrets are configured here. Before enabling public delivery, add approved media outside this public repository and replace the consultation demo with the approved booking flow.
