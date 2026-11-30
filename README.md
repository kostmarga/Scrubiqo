# Scrubiqo

Shopify theme for **scrubiqo.myshopify.com**, based on [Dawn](https://github.com/Shopify/dawn) (Online Store 2.0).

## Structure
`assets/` `config/` `layout/` `locales/` `sections/` `snippets/` `templates/`

## Local development
```bash
npm install -g @shopify/cli
shopify theme dev --environment development   # live preview
shopify theme push --unpublished --environment development   # upload as new theme
```

## Deploy
Connect this repo in Shopify admin: Online Store → Themes → Add theme → Connect from GitHub → `kostmarga/Scrubiqo`.

## Content & launch
Ready-to-paste copy is in `docs/content/` and the steps are in [`docs/LAUNCH-CHECKLIST.md`](docs/LAUNCH-CHECKLIST.md).
