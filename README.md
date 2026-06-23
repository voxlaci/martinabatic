# Martina Batič Website

Static personal artistic website for Martina Batič, designed as an elegant international conductor brand presence.

## Local Preview

```bash
python3 -m http.server 8770
```

Then open:

```text
http://127.0.0.1:8770/
```

## Structure

- `index.html` - page content and semantic structure
- `styles.css` - responsive editorial design
- `script.js` - language switcher, share rail and Ask AI concierge
- `assets/martina-portrait.jpg` - public artist portrait from OUR Recordings/Wix media
- `assets/hero-conductor.png` - generated editorial conducting-hands image, now used lower on the page

## Deployment

This is a static site. It can be deployed on Cloudflare Pages with:

- Framework preset: `None`
- Build command: empty
- Build output directory: `/`
- Root directory: `/`
- Branch: `main`
