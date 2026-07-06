# Lorrie G Studio

Static one-page site for Lorrie G Studio, a residential interior design practice in Providence, Rhode Island.

- Served via GitHub Pages at https://lorriegstudio.com
- Single self-contained `index.html` (no build step, no dependencies beyond Google Fonts)
- `CNAME` binds the custom domain

## Deployment

Pages is configured to deploy from the `main` branch, root directory. DNS is managed at Cloudflare:
apex CNAME (flattened) and `www` CNAME both point to `adambraff.github.io`, DNS-only (unproxied) so GitHub can provision TLS.
