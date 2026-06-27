# MAP — Migration Assurance Platform · Website

A single self-contained landing page (`index.html`). No build step, no dependencies — just static HTML, CSS, and a small amount of vanilla JS. Drop it on any static host.

## Before you publish

1. **Contact email** — replace `pilots@map.example` and `hello@map.example` (search the file; they appear in the CTA section and footer) with your real address.
2. **Trust Center link** — the "Open the verifier" buttons point to `/trust`. Wire that to your actual Trust Center route, or change the href.
3. **Domain / favicon** — favicon is inlined as an SVG data URI, so nothing else to upload.

## Host it

**Netlify (drag & drop)** — drag the folder onto https://app.netlify.com/drop. Done.

**Vercel** — `npm i -g vercel` then `vercel` from this folder, or import the repo in the dashboard. No framework preset needed (it's static).

**GitHub Pages** — push this folder to a repo, enable Pages on the branch root. The file must be named `index.html` (it is).

**AWS S3 + CloudFront** —
```bash
aws s3 cp index.html s3://YOUR_BUCKET/index.html --content-type text/html
# set the bucket's static-site index document to index.html, front with CloudFront for HTTPS
```

**Cloudflare Pages** — connect the repo, build command: none, output directory: `/`.

## Notes

- The hero "evidenceHash" box is a live demonstration of the determinism principle — it computes a real SHA-256 (via the Web Crypto API) over the input you type, with a deterministic JS fallback if `crypto.subtle` is unavailable. It is intentionally labelled as an illustration, not the product's row-level canonicalisation.
- Web Crypto needs a secure context, so the demo uses real SHA-256 when served over **https** (and on `localhost`); over plain `file://` it falls back to the JS hash. Either way it stays deterministic.
- Fonts load from Google Fonts (Space Grotesk, IBM Plex Sans, IBM Plex Mono) with system fallbacks, so the page renders fine even if the CDN is blocked.
- Responsive to mobile, keyboard-focusable, and respects `prefers-reduced-motion`.

## Local preview

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
