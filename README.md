# Varahi Visuals — Website

Official website for **Varahi Visuals**, an event photography and videography agency based in Paris / Île-de-France.

Live site (once deployed): `https://varahivisuals.com`

## Structure

```
index.html      → the entire site (single self-contained page, photos embedded inline)
images/         → (unused — photos are embedded directly in index.html as base64)
videos/         → gallery video collection (mp4 + poster thumbnails)
ads/            → hero presentation videos (English + French versions)
```

## Features

- **Bilingual (EN/FR)** — toggle in the header switches all text instantly, no page reload. Add more languages by extending the `translations` object near the bottom of `index.html`.
- **Photo gallery** — click any photo for a full-screen isolated view with next/prev navigation.
- **Video collection** — same isolated lightbox behavior, native video controls.
- **Hero presentation video** — auto-switches between `ads/hero-ad-en.mp4` and `ads/hero-ad-fr.mp4` based on the active language. Starts muted (browser requirement); visitors can unmute with the on-screen button.
- **Testimonials** — star-rated client quotes, translatable.
- **Contact form** — submissions are emailed via [FormSubmit](https://formsubmit.co) to `varahi-visuals@proton.me`, no backend required.

## Deploying (GitHub Pages, free, with a custom domain)

1. Push this repo to GitHub (or upload these files directly via "Add file → Upload files").
2. Go to **Settings → Pages**, set the source to your main branch, and save. GitHub will publish the site to `https://<username>.github.io/<repo>`.
3. Buy a domain from any registrar (e.g. Namecheap, OVH) if you don't already own one.
4. In your registrar's DNS settings, add the A records and CNAME that GitHub Pages requires (see [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)).
5. Back in **Settings → Pages**, enter your custom domain. GitHub provisions free HTTPS automatically.

## Important: activate the contact form

The first time someone submits the contact form, [FormSubmit](https://formsubmit.co) sends a one-time confirmation email to `varahi-visuals@proton.me`. Click the activation link in that email — after that, every inquiry is delivered automatically.

## Editing content

Everything lives in `index.html` — text, styles, and logic are all in one file for simplicity. Text content for both languages sits in the `translations` object near the bottom of the file, inside `<script>` tags.
