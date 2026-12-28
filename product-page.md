---
title: Product page
nav_order: 8
---

# Product page
{: .no_toc }

To edit the product page, open the theme editor and choose **Products > Default product** in the page selector at the top. Changes apply to every product that uses the template. To give some products a different page, create another template with **Create template** and assign it to those products in your admin.

1. TOC
{:toc}

## Product information

The main section of the page: photos on one side, product details on the other.

| Setting | What it does |
| --- | --- |
| Keep product information visible on scroll | The details stay in view while visitors scroll through the photos. |
| Show sticky add to cart bar | The price and add to cart button at the bottom of the screen once shoppers scroll past the buy buttons. It hides again at the end of the page, so the footer stays readable. |
| Sticky bar color scheme | The colors of the bar. |

### Media gallery

| Setting | What it does |
| --- | --- |
| Desktop layout | **Grid**, **Stack**, **Carousel**, **Carousel with thumbnails** or **Carousel with thumbnails on the side**. On phones, the photos become a swipeable carousel. |
| Enable image zoom | Photos open full screen, where shoppers can zoom in. |
| Media size on desktop | Large or Medium share of the page. |
| Image ratio | Portrait, Tall or Square. |
| Image fit | **Contain** keeps the whole product visible on its lit backdrop. **Cover** fills the frame. |
| Image shape | Rectangle, or the backdrop shape of **Theme settings > Shapes**. |

When shoppers choose a variant, its photo moves to the front. Videos and 3D models load only when shoppers play them.

## Product blocks

Add, remove and reorder these blocks in the **Product information** section.

| Block | What it shows |
| --- | --- |
| Badges | Sale, sold out, best seller and the badges from product tags (`badge:New formula`). **Badge text** adds a badge to every product that uses the template. |
| When to use | Morning, evening and the routine step, from the product tags `time:am`, `time:pm` and `step:2`, with the main active (`active:Vitamin C 15%`) when **Show main active ingredient** is on. See [Product tags](product-tags.md). |
| Subtitle | A line under the title. Leave **Text** empty to use the product subtitle metafield. Style: Label or Normal text. |
| Title | The product name, in Small, Medium or Large. |
| Vendor | The brand. |
| Product rating | Stars from your reviews app, with the rating value. |
| Highlights | **Key actives** as small tags (separate them with commas) and **Benefits** as a bulleted list with check marks. |
| Price | Price, compare-at price, unit price, the savings pill (**Show savings percentage**), and the tax note. |
| Variant picker | **Buttons** or **Dropdown**, with color swatches for options linked to a color category metafield. |
| Quantity selector | The quantity, following the product's quantity rules. |
| Buy buttons | Add to cart and accelerated checkout buttons (Shop Pay, Apple Pay and others), the Shop Pay Installments banner, and the purchase options for subscriptions. |
| Pickup availability | Whether the product can be picked up in your stores, without adding it to the cart. Shown when local pickup is on in **Settings > Shipping and delivery**. |
| Description | The product description. |
| Collapsible row | A heading that opens a text or a page, for example ingredients or how to use. Connect it to a product metafield to show different content on each product. |
| Tabs | Several texts in tabs. Each **Tab** shows a text, a metafield or a page. |
| Complementary products | Products that go with this one, chosen in the Shopify Search & Discovery app, with a quick add button. |
| Icon with text, Icon row | Short reassurances with an icon, for example free shipping or cruelty free. |
| Inventory status | "In stock", or the number of items left at or below the **Low stock threshold** of **Theme settings > Badges**. |
| Text | A short text. |
| Custom Liquid | Code for apps or custom content. |
| Apps | Blocks from your installed apps. |

## Subscriptions

For products with selling plans from Shopify Subscriptions or another subscription app, the **Buy buttons** block shows the purchase options:

| Setting | What it does |
| --- | --- |
| Show purchase options | One-time purchase and subscribe, with the price of each. |
| Select the subscription first | The subscription is chosen when the page opens. |
| Subscription perks | A short list of what subscribers get, shown under the subscribe option. |

The selling plan chosen is shown in the cart and at checkout.

## Sections under the product

The default product page comes with sections that read the product of the page, so one template serves every product:

- [Before and after](sections/skincare.md#before-and-after): uses the product photos whose alt text contains "Before" and "After".
- [Formula sheet](sections/skincare.md#formula-sheet): uses the `formula:` and `dose:` tags.
- [Texture under the light](sections/skincare.md#texture-under-the-light): uses the `texture:` tags.
- [Comparison table](sections/products.md#comparison-table): lights the column of the product.
- [Product of the hour](sections/products.md#product-of-the-hour), [Refill calculator](sections/skincare.md#refill-calculator), [FAQ](sections/storytelling.md#faq), [Related products](sections/products.md#related-products) and [Recently viewed](sections/products.md#recently-viewed).

Sections that need data a product doesn't have hide themselves on that product, so a product without `texture:` tags simply has no texture section.

## Gift card product

Gift cards use their own template, **Products > Gift card**, with a recipient form so shoppers can send the card to someone else by email, on a date they choose.
