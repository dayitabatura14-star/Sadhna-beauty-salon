# Linden Hair Studio – single-page salon website

A responsive one-page salon site built with HTML, CSS and vanilla JavaScript. No build step, no frameworks, all relative paths, ready for GitHub Pages.

## Folder structure

```
salon-website/
├── index.html        Page markup (all 8 sections)
├── css/style.css     Design tokens, layout, responsive rules, animations
├── js/main.js        Mobile menu, header on scroll, scroll reveal, lightbox, form
├── images/           Placeholder images (replace with real photos)
├── .nojekyll         Tells GitHub Pages to serve files as-is
└── README.md
```

## Run and preview locally

Option 1: double-click `index.html` to open it in a browser. Everything works except the form submission.

Option 2 (recommended, behaves like the live site): run a local server from the `salon-website` folder.

- VS Code: install the **Live Server** extension, right-click `index.html` → *Open with Live Server*.
- Python: `python -m http.server 8000`, then open http://localhost:8000
- Node: `npx serve .`

Test mobile layouts with browser DevTools (F12 → device toolbar).

## Before you publish

1. **Photos.** The files in `images/` are labelled colour placeholders. Download royalty-free salon photos from Unsplash or Pexels (search “hair salon”, “balayage”, “hair styling”), resize to about the size shown on each placeholder, export as JPG under ~200 KB, and save them with the same file names. Credit photographers in the footer if you wish.
2. **Business details.** Replace every `[bracketed]` placeholder in the Contact section (address, phone, email, hours) and the social links in the footer. The name “Linden Hair Studio” is fictional; change it in the `<title>`, logo and footer.
3. **Map.** In Google Maps, find the salon → Share → Embed a map → copy the `<iframe>` and paste it inside the `.map` div.
4. **Form.** Create a free form at https://formspree.io, then replace `YOUR_FORM_ID` in the form’s `action` attribute. Until then the form validates but shows a “not connected yet” message.

## Deploy to GitHub Pages

1. Create a new public repository and upload the contents of `salon-website/` (so `index.html` is at the repository root).
2. Go to **Settings → Pages**, set Source to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://<username>.github.io/<repository>/`.

## Features

- Sticky header with a slide-in mobile menu (keyboard and Escape support)
- Arch-shaped image frames as the signature visual motif
- Gentle hero load animation and one-time scroll reveals; all motion is disabled for users who prefer reduced motion
- Gallery lightbox with previous/next, arrow keys and Escape
- Accessible form validation with live status messages
- Skip link, semantic landmarks, visible focus states, WCAG AA text contrast
