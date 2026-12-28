---
title: Product tags
nav_order: 5
---

# Product tags and metafields
{: .no_toc }

Lucerna reads a few simple **product tags** to show when a product is used, its place in a routine, its actives, its dose and its texture. Tags are added in your Shopify admin, on each product page, in the **Tags** field (or in bulk with the product editor or a CSV import). They need no app and no setup, and shoppers don't see the tags themselves.

1. TOC
{:toc}

## Tags

Write the prefix in lowercase, followed by a colon. Upper and lower case after the colon are kept as you write them.

| Tag | Example | What it shows |
| --- | --- | --- |
| `time:am` | `time:am` | The product is used in the morning: a sun next to the price and "AM" on cards, "Morning" on the product page. |
| `time:pm` | `time:pm` | Used in the evening: a moon and "PM". Add both `time:am` and `time:pm` for products used morning and evening (a half sun). |
| `step:` | `step:2` | The product's step in a routine, shown with the time of use, for example "AM · Step 2". |
| `active:` | `active:Vitamin C 15%` | The main active ingredient, on cards and in the When to use block of the product page. |
| `formula:` | `formula:Vitamin C=15` | An active and its amount for the [Formula sheet](sections/skincare.md#formula-sheet), drawn to scale. Add one tag per active. The unit is set in the section. |
| `dose:` | `dose:0.5` | The amount used each time, in the pack unit, for the [Formula sheet](sections/skincare.md#formula-sheet) and the [Refill calculator](sections/skincare.md#refill-calculator). It replaces the amount set in the section for that product. |
| `texture:` | `texture:Finish=Satin` | A texture note for [Texture under the light](sections/skincare.md#texture-under-the-light), as a label and a value. Add one tag per note, for example `texture:Feel=Silky`. |
| `badge:` | `badge:New formula` | A custom badge on product cards and on the product page. |

{: .tip }
**Show when to use** in **Theme settings > Product cards** and the **When to use** block on the product page turn these details on or off everywhere.

## Metafields

Lucerna uses Shopify's standard metafields, so most review and catalog apps fill them in for you.

| Metafield | Where to set it | What it shows |
| --- | --- | --- |
| Product subtitle (`descriptors.subtitle`) | Product page in your admin, **Metafields** | The line under the product title, and the card label when **Product label** is set to Product subtitle. |
| Active ingredient (category metafield) | Product page in your admin, after choosing a product category such as Skin care | The card label when **Product label** is set to Key ingredient. Can also be used as a filter. |
| Product rating (`reviews.rating`, `reviews.rating_count`) | Filled in by your reviews app | Stars on cards, on the product page and in sections. |
| Color (category metafield) | Linked to the color option of a product | Color swatches on cards and in the variant picker. |

### Different content on each product

Collapsible rows and tabs on the product page accept **dynamic sources**: connect their content to a product metafield, such as a full ingredient list or how to use, and each product shows its own text. To create one, go to **Settings > Custom data > Products**, add a definition (for example a multi-line text called "Ingredients"), fill it in on each product, then connect it in the theme editor with the **Connect dynamic source** icon.

## Before and after photos

On product pages, the [Before and after](sections/skincare.md#before-and-after) section can use the product's own photos: give one photo an alt text containing the before label (for example "Before") and another the after label. Products without them hide the section. Use real, unretouched photos taken in the same light.
