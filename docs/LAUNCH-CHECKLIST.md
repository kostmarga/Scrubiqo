# Scrubiqo — Launch checklist (US market)

Steps done in the Shopify admin (they can't be done from the repo).
Admin: https://admin.shopify.com/store/scrubiqo

## 1. Store basics
- [ ] Settings → Store details: store currency **USD**, country **United States**, time zone, units (imperial)
- [ ] Settings → Languages: default language **English**

## 2. Theme
- [ ] Online Store → Themes → Add theme → Connect from GitHub → `kostmarga/Scrubiqo`, branch `main`
- [ ] Preview in Customize (home, product, header, footer)
- [ ] Add logo in the Header section

## 3. Product
- [ ] Products → Add product: title `Scrubiqo – Cordless Electric Cleaning Brush with 6 Heads`
- [ ] Description from `docs/content/product-description.html` (fill in or delete the `[...]` specs)
- [ ] Price in USD (about **$34.90** to match €29.90 — check the day's exchange rate), photos from `assets/scrubiqo-*.jpg`
- [ ] Home page → "Scrubiqo landing" section → select the product

## 4. Pages
- [ ] Pages: "About us" (`docs/content/about.html`)
- [ ] Pages: "Contact" with template `contact` (`docs/content/contact.html`)
- [ ] Content → Menus → footer: add the pages and policies

## 5. Policies & legal (US)
- [ ] Settings → Policies: create from template (refund, shipping, terms of service, privacy) and review them
- [ ] Settings → Taxes and duties: configure US sales tax collection
- [ ] Business name, address and email shown on the site
- [ ] Only make claims you can support (the FTC requires advertising claims to be truthful and substantiated); don't publish reviews you can't verify

## 6. Shipping, payments, domain
- [ ] Settings → Shipping and delivery: US rates and delivery times
- [ ] Settings → Payments, then place a test order
- [ ] Custom domain, then remove the storefront password

## 7. Fill in the "FILL IN" placeholders
- [ ] FAQ on the home and product pages (waterproof rating, battery, shipping, returns)
- [ ] "Shipping & returns" tab on the product page

---
## Status (already created in the store, all unpublished/draft)
- Theme "Scrubiqo" (unpublished) with logo, landing page, product page, header, footer
- Product "Scrubiqo – Cordless Electric Cleaning Brush with 6 Heads" (Draft, 34.90, 4 photos)
- Pages: About us, Contact, Refund Policy, Shipping Policy, Privacy Policy, Terms of Service (not visible)
- Policy drafts live in `docs/content/*.html`. Replace every `[...]` before publishing. Have them reviewed; they are not legal advice.
- Still manual: store currency → USD, footer menu links, Settings → Policies (paste the same text), tax, shipping rates, payments, publish theme/product/pages.

## ⚠ Before launch: remove TEST reviews
The unpublished Shopify theme "Scrubiqo" contains 3 sample reviews labeled `[TEST]` (Customize → Scrubiqo landing → Review blocks) to check the layout. They are NOT in this repo. Delete them and only add real customer reviews.
