# CalmDil — Complete Jekyll website

A responsive, professional Jekyll website starter using CalmDil's teal, aqua, coral and white brand palette.

## Pages
Home · About · Psychiatric Tele Consultation · FAQs · Contact · Privacy · Medical Disclaimer · Custom 404.

**No booking page is included.** All appointment enquiries link to WhatsApp: +91 63098 58666.

## Included folders
- `_layouts/`, `_includes/`, `_sass/`
- `assets/css/`, `assets/js/`
- `assets/images/` and `assets/images/placeholders/`
- `assets/icons/`
- `assets/docs/` with image and launch checklists

## Publish on GitHub Pages
1. Extract this ZIP.
2. Create a GitHub repository, e.g. `calmdil-website`.
3. Upload the contents of this folder to the repository root (not the ZIP or outer folder).
4. Go to **Settings → Pages**.
5. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for the Pages deployment to complete.

The included `CNAME` file is set to `calmdil.com`. Add `calmdil.com` in Settings → Pages → Custom domain, then configure DNS at your registrar using the current GitHub Pages instructions. Enable HTTPS once DNS is verified.

## Run locally
Install Ruby and Bundler, then run:
```bash
bundle install
bundle exec jekyll serve
```
Open `http://localhost:4000`.

## Update images
Read `assets/docs/IMAGE-GUIDE.md`. Replace sample assets with licensed/consented photos and keep the filenames or update the relevant image paths.

## Before launch
Review `assets/docs/CONTENT-CHECKLIST.md`. Add verified clinician credentials, service scope, fees and policies. Review privacy and medical content against actual practice and applicable requirements.

This is an informational starter site, not a patient portal, booking system, emergency service or medical advice. No patient enquiry form or medical-record upload is included.
