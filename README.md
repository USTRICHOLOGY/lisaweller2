# Weller Trichology

One-page site for Weller Trichology (Lisa Weller, inside Twirl Salon, San Antonio): a custom-coded page with a Shopify storefront behind it. This is the second direction, built on Lisa's own layout. The first direction is in the `lisaweller` repo.

## What is here

- `index.html`: the whole page (markup, styles and script in one file).
- `assets/`: the logo files, Lisa's portrait, her three consultation photos and the five product photos.

Nothing needs building: open `index.html`, or serve the folder with any static host.

## How the page is put together

- Opening: Lisa's headline and portrait, with "Text to book a consultation" and "Book online".
- What does a trichologist do? Lisa's answer, with a photo of her using the scope beneath it.
- The Weller Way: the five steps, side by side. Step five links to Twirl Salon.
- Meet Lisa Weller: her letter, with her saying and a close-up photo part way through.
- Ready to begin?: a photo of Lisa with a client, then the three appointments, each linked to its booking page at Twirl Salon (Meevo), plus address, phone and email.
- Order Your Tools: the five products, with a bag that hands over to Shopify checkout.

The photos are shown whole and as supplied, with no colour work. Text and photos come into focus as they are scrolled into view. This is switched off for visitors who ask for reduced motion.

## Connecting the store

Near the top of the script in `index.html` there is a block called `SHOPIFY SETTINGS`.

- Set `domain` in `WT_STORE` to the store's `myshopify.com` address (leave it empty if the page runs inside the Shopify theme).
- Give each product in `WT_PRODUCTS` its Shopify `variantId`. With those in place, "Check out" sends the bag to Shopify checkout.

Prices are not shown on the page. They appear at Shopify checkout.

## Still open

- Shopify store address and variant IDs (until then, "Check out" shows a preview note).
- The five steps show their titles only. A line for each can be added if Lisa supplies one.
