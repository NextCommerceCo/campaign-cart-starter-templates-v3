# Repo Memory — campaign-cart-starter-templates-v3

## Purpose
SDK **0.3.x** archive. Reference only — do not add new work here.

Active 0.4.x templates live in the separate `campaign-cart-starter-templates` repo.

---

## Repo Structure
```
campaign-kit-templates-v3/
├── _data/
│   └── campaigns.json
├── src/
│   ├── demeter/
│   ├── limos/
│   ├── olympus/
│   ├── olympus-mv-single-step/
│   ├── olympus-mv-two-step/
│   ├── shop-single-step/
│   └── shop-three-step/
└── package.json
```

## Each src/[slug]/ Structure
```
[slug]/
├── _layouts/
│   └── base.html
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── config.js
└── [page].html
```

---

## Dev server preview URLs (localhost:3000)

| Template | Pages |
|----------|-------|
| demeter | /demeter/checkout/ · /demeter/upsell/ · /demeter/receipt/ |
| limos | /limos/checkout/ · /limos/upsell/ · /limos/receipt/ |
| olympus | /olympus/checkout/ · /olympus/upsell/ · /olympus/receipt/ |
| olympus-mv-single-step | /olympus-mv-single-step/checkout/ · /olympus-mv-single-step/upsell-mv/ · /olympus-mv-single-step/receipt/ |
| olympus-mv-two-step | /olympus-mv-two-step/select/ · /olympus-mv-two-step/checkout/ · /olympus-mv-two-step/upsell-mv/ · /olympus-mv-two-step/receipt/ |
| shop-single-step | /shop-single-step/checkout/ · /shop-single-step/upsell/ · /shop-single-step/receipt/ |
| shop-three-step | /shop-three-step/information/ · /shop-three-step/shipping/ · /shop-three-step/billing/ · /shop-three-step/upsell/ · /shop-three-step/receipt/ |

---

## JS Files Per Template

| Template | JS Files |
|----------|----------|
| demeter | checkout.js, upsells.js |
| limos | checkout.js, checkout-limos.js, upsells.js |
| olympus | checkout.js, upsells.js |
| olympus-mv-single-step | checkout.js, checkout-olympus-mv-full.js, upsells-up01-mv.js |
| olympus-mv-two-step | checkout.js, checkout-olympus-mv-selection.js, upsells-up01-mv.js |
| shop-single-step | upsells.js |
| shop-three-step | checkout-shop-three-billing.js, checkout-shop-three-shipping.js, upsells.js |

---

## .gitignore
- `_site/` (build output)
- `node_modules/`
