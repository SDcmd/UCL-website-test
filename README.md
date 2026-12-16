# Universal Corporation Limited website

A single-page static site. Everything (styles, scripts, product pack images and section photos) is inside `index.html`.

## Publish on GitHub Pages

1. Create a repository on GitHub (for example `ucl-website`) and upload **all** files in this folder,
   including the hidden ones: `.nojekyll` and `.well-known/security.txt`.
2. In the repository go to **Settings → Pages**. Under "Build and deployment" choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://<your-username>.github.io/<repository>/`.

## Use the ucl.co.ke domain

1. The `CNAME` file already contains `ucl.co.ke`. In **Settings → Pages → Custom domain** enter `ucl.co.ke`.
2. At your domain registrar, replace the current records for `ucl.co.ke` with these A records:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   and add a CNAME record `www` → `<your-username>.github.io`.
3. When GitHub shows the certificate is ready, tick **Enforce HTTPS**.

Not using ucl.co.ke? Delete `CNAME` and replace `https://ucl.co.ke/` in `index.html`, `robots.txt`,
`sitemap.xml` and `.well-known/security.txt` with your real address.

## Contact form

By default the form opens the visitor's email app. To receive messages directly in an inbox:

1. Create a free form at https://formspree.io with the address that should receive messages.
2. Copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
3. In `index.html`, find `<meta name="ucl-form-endpoint" content="">` near the top and paste the
   endpoint between the quotes. Nothing else needs changing.

## Extra protection (recommended)

GitHub Pages blocks large traffic floods itself but cannot rate-limit or filter bots. Put the domain
behind Cloudflare (free plan): turn on **Bot Fight Mode**, set SSL to **Full (strict)**, enable
**Always Use HTTPS**, and add a rate-limiting rule. Use **Under Attack** mode during an attack.

## Editing the scripts

The page has a Content Security Policy that only runs scripts whose fingerprints are listed in it.
Text, styles and the form endpoint can be edited freely, but if you change any code inside a
`<script>` block, the policy must be regenerated or that script will stop running.
