---
title: Getting started
nav_order: 2
---

# Getting started
{: .no_toc }

1. TOC
{:toc}

## Install Lucerna

1. In your Shopify admin, go to **Online Store > Themes**.
2. Find Lucerna in the Shopify Theme Store and choose **Try theme** to preview it in your store, or **Add theme** after buying it. The theme is added to your theme library, unpublished.
3. Choose **Customize** to open the theme editor. Your live store doesn't change until you choose **Publish**.

{: .tip }
Set up the theme while it is unpublished. When everything looks right, open the **...** menu next to it in **Online Store > Themes** and choose **Publish**.

## The theme editor

The theme editor has three areas:

- **Sections** (left sidebar): the sections of the page you are viewing, grouped as Header, Template and Footer. Choose **Add section** to add one, drag the handle to reorder, and use the eye icon to hide a section without deleting it.
- **Theme settings** (paint brush icon): settings that apply to the whole store, such as the light of the hour, colors, fonts and product cards. See [Theme settings](theme-settings.md) and [Daylight](daylight.md).
- **Preview** (center): the page you are editing. Use the page selector at the top to switch between the home page, products, collections and other templates.

Sections contain **blocks**: the heading, text, products or steps inside a section. Choose a section to see its blocks, then **Add block** to add more.

Most settings that accept text, images or links also accept **dynamic sources**: choose the **Connect dynamic source** icon next to the setting to show a metafield instead of fixed content, so each product or article shows its own value.

### Seeing another hour in the editor

Lucerna changes with the visitor's local time. To check how your store looks in the morning, at sunset or at night, drag the small sun along the line under the header (or use the arrow keys on it). Choose **Back to now** to return to the real time. Visitors can do the same unless you turn it off in the header settings.

## Setup checklist

Following this order avoids redoing work:

1. **Products and collections.** Add your products with photos, variants (for example Size) and descriptions, then group them in collections. Product photos on a transparent background (PNG) give the best result: see [Product photos](#product-photos).
2. **Product tags.** Tag your products with when to use them and their routine step, for example `time:am` and `step:2`. See [Product tags](product-tags.md).
3. **Menus.** In your Shopify admin, go to **Content > Menus** and build your main menu and footer menus. Nested links become drop-down or mega menus.
4. **Logo and favicon.** In the theme editor, open **Theme settings > Logo and favicon**. Add a light version of your logo in the header settings for the transparent header and for the night.
5. **Daylight.** Choose how the light follows the hour, and whether the store turns dark at night. See [Daylight](daylight.md).
6. **Colors and fonts.** Adjust the color schemes and the fonts in **Theme settings > Colors** and **Typography**.
7. **Product of the hour.** Choose a morning product and an evening product in **Theme settings > Product of the hour**.
8. **Header and footer.** Choose your menu, the morning and evening routine links and the footer content. See [Header and footer](header-and-footer.md).
9. **Home page.** Replace the preset images and text section by section. See [Sections](sections/index.md).
10. **Product page.** Choose the blocks you need. See [Product page](product-page.md).
11. **Collection page.** Set up filters in the Shopify Search & Discovery app, then choose the grid and pagination. See [Collections and search](collections-and-search.md).
12. **Cart.** Choose drawer or page, and set your free shipping threshold. See [Cart](cart.md).
13. **Social media links.** Add your accounts in **Theme settings > Social media**.

## Product photos

Lucerna places every product photo on a backdrop lit by the hour, with a shadow under the product.

- **Transparent PNG photos** (the product cut out, with no background) look best: the product stands in the light, its shadow turns with the sun and, if you turn them on, product-shaped shadows and reflections follow it.
- **Photos on a white background** work too: turn on **Blend product photos with backdrop** in **Theme settings > Product cards** so the white takes the color of the backdrop, and keep **Cast product-shaped shadows** off.
- **Photos shot on a colored backdrop or in a scene** work best with **Product photo edges** set to **Soft** or **Automatic** in **Theme settings > Daylight**, which fades their edges into the light.

Use the same ratio and a similar framing for every product, so cards line up in grids and carousels.

## Images

Lucerna loads every image at the size each screen needs, so you can upload large files. For sharp results:

| Image | Recommended size |
| --- | --- |
| Hero and full-width images | 2400 x 1600 px or more, landscape. For the Lit frame hero, a portrait photo with the subject in the middle |
| Product photos | 2000 px on the longest side, the same ratio for every product, ideally PNG on a transparent background |
| Collection images | 1600 px wide or more |
| Ingredient images (Ingredient orbit) | PNG on a transparent background, about 800 px |
| Logo | PNG or SVG with a transparent background, plus a light version for dark images and the night |
| Favicon | 32 x 32 px PNG |

### Focal points

When a section crops an image, Lucerna keeps its **focal point** in view. To set it, choose the image in the theme editor, then **Edit** and drag the focal point onto the most important part of the photo, for example the product. The focal point applies everywhere the image is used, and on phones it decides what stays in view.

## Languages

The theme's storefront text is translated into English, French, German, Italian, Portuguese (Brazil) and Spanish, and the theme editor into the same languages. To sell in several languages, add them in **Settings > Languages** and turn on the language selector in the header or footer. To change a text, for example the "Add to cart" label, go to **Online Store > Themes**, open the **...** menu next to Lucerna and choose **Edit default theme content**.
