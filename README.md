# Travel with Will

Website for **Travel with Will**, a travel agency specializing in tailor-made trips to Europe.

Plain HTML/CSS/JS with no build step. Open `index.html` in a browser, or host the folder anywhere (GitHub Pages, Netlify, Vercel...).

## Pages
| File | Page |
|---|---|
| `index.html` | Landing page |
| `why-book.html` | Why Book With Me (benefits, comparison, process, FAQ) |
| `destinations.html` | Destinations (Italy, France, Greece, Spain & Portugal, Switzerland, UK & Ireland, Central Europe, Netherlands & Belgium) |
| `blog.html` | Blog index |
| `post-*.html` | Four blog articles |
| `contact.html` | Contact / trip request form |

## Brand
- Primary `#533de3`, secondary `#ffffff` (set as CSS variables at the top of `css/style.css`)
- Headings: Playfair Display; body text: Inter (Google Fonts)

## Before going live
- [ ] Replace the placeholder email (`hello@travelwithwill.com`) and phone (`(555) 000-0000`) on every page
- [ ] Add real social media links (the icons currently point to `#`)
- [ ] Connect the contact and newsletter forms to a form service (e.g. Formspree, Netlify Forms, or your CRM). Add an `action="..."` and `method="POST"` to the `<form>`; until then the form only shows a thank-you message and sends nothing
- [ ] Add your personal story to `why-book.html` (marked with a comment) and a photo of yourself if you'd like
- [ ] Add real client testimonials when you have them
- [ ] Photos are hot-linked from Unsplash (free to use). Swap in your own travel photos any time

## Publish with GitHub Pages
Repository → Settings → Pages → Source: `main` branch, `/ (root)`.
