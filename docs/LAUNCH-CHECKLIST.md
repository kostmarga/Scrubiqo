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
