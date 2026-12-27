# CalmDil Jekyll website

A responsive starter website for **CalmDil** using Jekyll and GitHub Pages.

## Included
- Home, About, Consultation, Contact and Privacy pages
- Responsive navigation and mobile layout
- CalmDil-inspired teal, aqua and coral palette
- Custom SVG logo, favicon, hero illustration and service/contact icons
- Phone, WhatsApp, email and Instagram links
- Basic SEO tags and sitemap plugin configuration

## Before publishing
1. Review every page and replace or remove any service descriptions that do not match your actual clinical services.
2. Add the clinician's name, qualifications, registration details, consultation fees, availability, and booking process as applicable.
3. Review the privacy notice against your actual data handling and legal obligations. Do not claim that communications are secure unless your systems support that claim.
4. Confirm the phone and WhatsApp number and the Instagram profile are correct.
5. Consider adding a proper appointment booking system only after selecting and reviewing a suitable provider.

## Run locally
Install Ruby and Bundler, then run:

```bash
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000`.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `calmdil-website`.
2. Upload all files in this folder to the repository root.
3. In GitHub, open **Settings → Pages** and choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait for the Pages build to complete.

## Connect calmdil.com
In **Settings → Pages**, add `calmdil.com` as the custom domain and enable HTTPS when available. Configure the DNS records at your domain registrar according to the current GitHub Pages instructions. Commonly, the apex domain uses GitHub Pages A records and `www` uses a CNAME to your GitHub Pages hostname; use the exact values shown by GitHub for your repository.

## Important
This is a starter informational site, not a patient portal. It does not collect patient details or medical records. The site is not an emergency service. Review all clinical, privacy, accessibility and regulatory content before launch.
