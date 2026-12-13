# cyberml.ai

Website for CyberML — applied AI consulting (Generative AI, LLMs, RAG, multi-agent systems and evaluation).

Static pages served by GitHub Pages. No build step.

## Structure

```
index.html        the site
assets/logo.jpg   logo, favicon and social preview image
subrosa/          Subrosa product pages (own stylesheet, same header and footer)
  index.html        product overview
  support/          support page: contact alias and FAQ (App Store "Support URL")
  privacy/          privacy policy (App Store "Privacy Policy URL")
macguardian/      MacGuardian product page (download, install steps)
.nojekyll         serve files as-is (skip Jekyll)
```

## Contact form

The form posts to [FormSubmit](https://formsubmit.co), which forwards each message to the CyberML inbox. The first submission sends a one-time activation email to that inbox; click the link in it to start receiving messages. After activation, FormSubmit gives you a random alias string you can put in the form's `action` URL in place of the email address, so the address no longer appears in the page source.

## Custom domain

To serve the site at `cyberml.ai`:

1. In the repo, go to **Settings → Pages → Custom domain** and enter `cyberml.ai`. (This adds a `CNAME` file.)
2. At your DNS provider, point the apex domain at GitHub Pages with four `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Add a `CNAME` record for `www` pointing to `cyberml-llc.github.io`.
3. Once DNS resolves, tick **Enforce HTTPS**.

## Subrosa pages

- Support: https://www.cyberml.ai/subrosa/support/
- Privacy policy: https://www.cyberml.ai/subrosa/privacy/

The privacy policy mirrors the Privacy page inside the app (`Subrosa/Legal/LegalDocument.swift` in the app repo). Change both together and update the "Last updated" date. When the app is live, swap the "Coming soon to the App Store" label on `subrosa/index.html` for the App Store link.

## MacGuardian downloads

The MacGuardian source is private; its `.dmg` is published as a GitHub Release of **this** public repo, tagged `macguardian-vX.Y.Z`, with the asset always named `MacGuardian.dmg`. The page and the homepage card link to `releases/latest/download/MacGuardian.dmg`, which serves the newest non-pre-release release, so keep releases in this repo for MacGuardian only (or switch those links to a versioned URL). Publish with `scripts/publish-dmg.sh` in the MacGuardian repo.
