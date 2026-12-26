# Marketplace Main Image Requirements 2026 (sourced, verified)

A side-by-side reference of main image rules for **Amazon, TikTok Shop, Shopee, Temu and AliExpress**, each value tied to the platform's official help page and a verification date.
Maintained as open data alongside [CheckMainImage](https://checkmainimage.com/) — last verified **2026-12-22**.

> Nothing here is legal advice. Marketplace rules change by region and category; the official page in the last column always wins.

## At a glance

| Platform | Minimum edge | Recommended | Background | Aspect | Product fill | Formats | Max file | Official source (verified) |
|---|---|---|---|---|---|---|---|---|
| Amazon | 1000 px | 2000x2000 | RGB 255,255,255 | 1:1 or portrait | ~85% | JPG / PNG | 10 MB | [2026-12-20](https://sellercentral.amazon.com/gp/help/external/1881) |
| TikTok Shop | 600 px | 600x600 minimum (no official recommended size) | Solid colour, white preferred | 1:1 (square) | ~60% | JPG / PNG | — | [2026-12-20](https://www.tiktokshopglobalselling.com/zh-cn/newsroom/detail/079ed796-9809-4598-94d8-039176730296) |
| Shopee | 500 px | 500x500 minimum (no official recommended size) | Solid colour, white preferably | 1:1 (square) | ~60% | JPG / PNG | 2 MB | [2026-12-20](https://deo.shopeemobile.com/shopee/seller/seller_cms/be030f113137316614579eda0aa354fe/SG%20Mall%20Guidelines%202020.pdf) |
| Temu | 800 px | 800x800 minimum (non-apparel); 1340x1785 apparel (3:4) | Solid colour; pure white recommended | 1:1 (square) | — | JPG / PNG | 3 MB | [2026-12-22](https://partner.temu.com/documentation?menu_code=38e79b35d2cb463d85619c1c786dd303&sub_menu_code=d7943785ff2e4185976170f07924256e) |
| AliExpress | 800 px | 800x800 minimum (ratio 1:1 to 1:1.3) | White or clean solid background recommended | 1:1 to 1:1.3 | — | JPG / PNG | 5 MB | [2026-12-22](https://rule.aliexpress.com/rule-channels/36963666/289329595) |

## The six checks this table maps to

| # | Check | Requirement | Reliability |
|---|---|---|---|
| 1 | Pure white background | RGB 255,255,255 | reliable |
| 2 | Image dimensions | Long edge >= 1000 px (2000x2000 recommended) | reliable |
| 3 | Product fill ratio | About 85% of the frame | estimate |
| 4 | No watermark / text / border | None | review |
| 5 | No extra objects or props | Main image shows the product only | review |
| 6 | Format & file size | JPG or PNG, < 10 MB | reliable |

## Platform notes

### Amazon

Official Product image requirements (help page 1881). Pure white is mandatory; 85% product fill.

Source: <https://sellercentral.amazon.com/gp/help/external/1881> · verified 2026-12-20

### TikTok Shop

SEA cross-border publishing rules + seller university guides (SEA / JP / US / MX). Market and category exceptions apply: MX requires pure white; video cap 100MB (US guide says 5MB); home-textile category >=800x800, recommends 1280x1280.

Source: <https://www.tiktokshopglobalselling.com/zh-cn/newsroom/detail/079ed796-9809-4598-94d8-039176730296> · verified 2026-12-20

### Shopee

Shopee Mall Listing Guidelines + seller education hub (TW) + bulk upload manual. Fill ratio differs by document/market: 60% Mall cover, 70% listing-quality guide, 80% TW seller centre. No official 1024x1024 or 3:4 requirement in first-party sources.

Source: <https://deo.shopeemobile.com/shopee/seller/seller_cms/be030f113137316614579eda0aa354fe/SG%20Mall%20Guidelines%202020.pdf> · verified 2026-12-20

### Temu

Temu Partner Platform, Developer Guide > Product Listing Instructions: Non-Apparel Carousel Images 3-10, aspect ratio 1:1, width >=800 px, height >=800 px, <=3 MB, JPEG/JPG/PNG; Apparel Carousel Images 3-10, aspect ratio 3:4, width >=1340 px, height >=1785 px, <=3 MB, JPEG/JPG/PNG; Product Description images <=50, aspect ratio >=1:3, width/height >=480 px, <=3 MB; Product Video <=1, <=60 s, >=720P, <=100 MB. The listing documentation fixes no fill ratio and no mandatory background colour - confirm category guidance in Seller Center.

Source: <https://partner.temu.com/documentation?menu_code=38e79b35d2cb463d85619c1c786dd303&sub_menu_code=d7943785ff2e4185976170f07924256e> · verified 2026-12-22

### AliExpress

Global AliExpress product posting specification (rule.aliexpress.com), section 4 Image rules: image ratio between 1:1 and 1:1.3, pixels above 800x800, file size no more than 5 MB, at least 2 images with 5 recommended; white-background and lifestyle images are recommended to improve conversion; SKU images must match the selected SKU. The published rule phrases the size / ratio / 5 MB wording as "recommended to meet" (建议满足).

Source: <https://rule.aliexpress.com/rule-channels/36963666/289329595> · verified 2026-12-22

## Using this data

- Star / fork if you want to track changes.
- Corrections welcome: open an issue with the official help-page URL and the date you saw it.
- Machine-friendly copy: [`rules-2026.json`](./rules-2026.json) in this repo.

## Check your own photo

Everything above is what [CheckMainImage](https://checkmainimage.com/) checks in the browser — six checks per photo, a pure-white rebuild at 2000×2000, and 11 export presets. Photos are processed locally and never uploaded; single images are free with no signup.

## License

Data is published under CC BY 4.0 — reuse with attribution and a link to <https://checkmainimage.com/>.
