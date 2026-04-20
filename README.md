# Kigumi

Starting. Scaling. Transacting. Structured right.

The public website for Kigumi Solutions Pty Ltd — a collaboration platform for Australian accountants, bringing commercial legal and tax structuring into the accountant's matter via Consulta Mirabilis Pty Ltd and a Chartered Tax Adviser.

## Stack

Single-page static site. No build tooling. Deployed via GitHub Pages to [kigumi.au](https://kigumi.au).

- `index.html` — the complete site (HTML, CSS, and a small amount of JS inline)
- `assets/` — Kigumi logo and mark SVGs (horizontal lockup and standalone mark, dark brown and sand variants)
- `CNAME` — custom domain configuration for GitHub Pages (currently: kigumi.au)

## Deployment

1. Push to the `main` branch.
2. GitHub Pages rebuilds automatically.
3. DNS for kigumi.au needs to point at GitHub Pages (see below).
4. kigumi.solutions and kigumi.net.au should 301-redirect to kigumi.au (configure at the registrar).

### DNS records for kigumi.au

At the domain registrar, set:

- **A records** for the apex (kigumi.au) pointing to GitHub Pages:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
- **CNAME record** for www pointing to `<your-github-username>.github.io`

## Post-deploy tasks

Known items to action once the site is live:

- [ ] **Formspree form endpoint.** The contact form action attribute in `index.html` is a placeholder: `https://formspree.io/f/REPLACE_WITH_FORMSPREE_ID`. Create a form at formspree.io and replace the endpoint with the real one.
- [ ] **hello@kigumi.au email alias.** The site links to hello@kigumi.au in the contact section and footer. Email currently runs on the kigumi.solutions domain in M365. Add kigumi.au as an accepted domain and set up the alias when ready.
- [ ] **301 redirects** for kigumi.solutions and kigumi.net.au → kigumi.au at the registrar.
- [ ] **Brand pattern plates.** The site uses the Kigumi mark quietly as an accent on three sections at low opacity. The brand guide's two dedicated pattern plates (dark brown and sand joinery patterns) are not yet applied — swap in when available.

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Brand

Colours, typography and imagery follow the Kigumi brand guide. Primary palette: deep brown (#402a1c), mid brown (#6b4e3e), sand (#e1bc92), sand-light (#e8d1bc), parchment (#faf5ed) and the supporting neutrals. Typography: Nunito (display) and DM Sans (body) as free-web alternatives to Avenir and Modern Era.

## Contact

[hello@kigumi.au](mailto:hello@kigumi.au) — Perth, Western Australia
