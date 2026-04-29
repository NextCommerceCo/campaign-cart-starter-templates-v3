# Campaign Cart Starter Templates — v3 Archive

SDK **0.3.x** reference templates for [next-campaign-page-kit](https://github.com/NextCommerceCo/next-campaign-page-kit).

> **Archive only.** These templates target the 0.3.x SDK. For current 0.4.x templates see [campaign-cart-starter-templates](https://github.com/NextCommerceCo/campaign-cart-starter-templates).

---

## Templates

| Slug | Funnel type |
|------|-------------|
| `demeter` | Single-step checkout |
| `limos` | Single-step checkout with native bundle qty |
| `olympus` | Single-step checkout |
| `olympus-mv-single-step` | Single-step with multi-variant |
| `olympus-mv-two-step` | Two-step with variant select then checkout |
| `shop-single-step` | Shop-style single-step |
| `shop-three-step` | Shop-style three-step (info → shipping → billing) |

Each template includes checkout, upsell(s), and receipt pages.

---

## Preview locally

```bash
git clone https://github.com/NextCommerceCo/campaign-cart-starter-templates-v3.git
cd campaign-cart-starter-templates-v3/campaign-kit-templates-v3
npm install
npm run dev
```

---

## npm scripts

Run inside `campaign-kit-templates-v3/`:

```bash
npm run dev        # interactive campaign picker + dev server
npm run build      # build all campaigns to _site/
npm run clone      # duplicate a campaign with a new slug
npm run config     # set Campaigns App API keys
npm run compress   # optimise images
```

---

## SDK documentation

- [Official docs](https://developers.nextcommerce.com/docs/campaigns/campaign-cart/)
- [SDK source](https://github.com/NextCommerceCo/campaign-cart)
