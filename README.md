# Babu Carpenter Service: one-page site (draft)

Plain HTML/CSS/JS, no build step. Open `index.html`, or serve the folder (`npx serve .`).
Generated from `../_build` (`node build.mjs ./clients.mjs`). Edit content in `_build/clients.mjs` and rebuild, or edit this folder by hand once the generator is retired.

## Confirm with the client
- [ ] ADDRESS: listings disagree (Neeladri Nagar / Siraj Layout, Hulimangala Rd 560105 vs. Gollahalli Main Rd near Aratt Requizza 560100). The site uses the first
- [ ] The "available 24 hours" claim
- [ ] WhatsApp on 090354 09782 (assumed)
- [ ] Add the confirmed address to his Google Business Profile (it currently shows none)

## Before going live
- [ ] Replace the placeholder photos in `assets/img/` with 6–10 of the client's own project photos (their Google listing already has some). Keep the file names, or update `_build/clients.mjs`.
- [ ] Delete every element marked `data-remove-before-launch` (the preview strip at the top and the "Draft: sample photos" note in Work).
- [ ] Update `CREDITS.md` once the stock photos are gone.
- [ ] Set the real domain in `<link rel="canonical">`, the `og:` tags and the JSON-LD `url` (currently `https://babu-carpenter-service.pages.dev/`).
- [ ] Optional: add a Web3Forms key in `assets/js/site-config.js` if the client also wants enquiries by email (the form currently opens WhatsApp with the details filled in).

## After launch
- [ ] Add the site link to the client's Google Business Profile.
