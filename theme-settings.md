---
title: Theme settings
nav_order: 4
---

# Theme settings
{: .no_toc }

Theme settings apply to the whole store. In the theme editor, choose the paint brush icon in the left sidebar to open them. The light of the hour has its own page: see [Daylight](daylight.md).

1. TOC
{:toc}

## Logo and favicon

| Setting | What it does |
| --- | --- |
| Logo | Your logo image. Without one, the store name is shown in the heading font. |
| Desktop logo width | Width of the logo on large screens. |
| Mobile logo | Optional. A compact or stacked version of your logo for phones. |
| Mobile logo width | Width of the logo on phones and tablets. |
| Favicon | The small icon in browser tabs. 32 x 32 px PNG recommended. |

A light version of the logo, used over dark hero images and at night, is set in the header: see [Transparent header](header-and-footer.md#transparent-header).

## Colors

### Color schemes

Every section has a **Color scheme** setting. Lucerna comes with six schemes: two light ones (white and warm white), two soft tints (sage and stone) and two dark ones. Edit a scheme once and every section that uses it changes.

| Color | Used for |
| --- | --- |
| Background, Text | The section background and its text. |
| Accent | Links and highlights. |
| Lines | Borders and dividers. |
| Shadow | The color of shadows, including the shadows of the products. |
| Product image backdrop, Product image backdrop text | The backdrop behind product photos in cards and galleries, and text on it. |
| Primary button, Primary button label | Solid buttons. |
| Secondary button, Secondary button label | Outlined buttons. |
| Input background, Input text, Input border | Form fields. Keep at least 3:1 contrast between the input border and the background. |

Light schemes take the tint of the hour and turn dark at night when those settings are on: see [Daylight](daylight.md#color-schemes-and-the-night).

### Badges

Colors of the sale, sold out and custom badges, the savings pill on the product page and the rating stars. The sale badge is amber with dark text by default, for a contrast above 4.5:1. If you choose another color, keep the text readable on it.

## Typography

### Headings

| Setting | What it does |
| --- | --- |
| Font | Heading font, also used for the interface. |
| Light large headings | Page titles and section headings use a light weight of the heading font, when the font has one. |
| Editorial serif for large headings | Page titles, section headings and large numbers use the **Editorial font**; the rest of the interface keeps the heading font. |
| Editorial font | The serif used for large headings. |
| Italic words in headings take the color of the hour | Italic words take the accent of the hour: blue-grey at dawn, gold in the morning, bronze at noon, terracotta at sunset, champagne at night. |
| Section headings | Left or Centered: one alignment for the heading of every section, so the whole store reads the same way. |
| Heading presence | **Delicate** keeps headings small, **Bold** larger, **Statement** very large. |
| Accent the last word of headings | Headings without an italic word get their last word in the accent italic. Put a word in italic yourself to choose it. |
| Font size scale, Text case, Letter spacing | Size, case and spacing of headings. |

### Body text and labels

| Setting | What it does |
| --- | --- |
| Font, Font size scale | Body text font and size. |
| Measurements | A monospaced font for times, doses, percentages and small labels. |
| Labels: Text case | Default or Uppercase for navigation, badges and small headings. |

## Layout

| Setting | What it does |
| --- | --- |
| Page width | Narrow, Normal or Wide. |
| Page margin | Space at the sides of the page on large screens. Margins are smaller on mobile. |
| Section spacing | Compact, Normal or Airy space between sections. Each section can override it. |
| Grid spacing | Space between cards in grids. |

## Shapes

| Setting | What it does |
| --- | --- |
| Backdrop shape | Rounded or Square backdrop behind product photos. |
| Image corner radius, Button corner radius, Input corner radius | Roundness of images, buttons and form fields. |
| Button text case | Default or Uppercase. |
| Button hover | **Darker shade of the button color**, or **Hover color**: the color a dark solid button takes when the light crosses it on hover. |

## Product cards

### Image

| Setting | What it does |
| --- | --- |
| Lit panel behind product carousels | Shows product carousels inside a rounded panel lit by the hour. |
| Product backdrops | **Clear**: no backdrop, a soft shade when pointed. **Minimal**: a thin border. **Lit**: the glow and horizon of the Daylight backdrops. |
| Image ratio | Portrait, Tall or Square. |
| Image fit | **Contain** keeps the whole product visible; **Cover** fills the frame. |
| Image padding | Space around the product inside the card. |
| Blend product photos with backdrop | Photos with a white background take the backdrop color. |
| Show shadow under products | The shadow of the hour under each product. |
| Show second image on hover | The second photo of the product appears when pointed. |
| Show border around the photo | A thin border around the backdrop. |
| Light the photo on hover | A soft glow in the color and position of the light of the hour. |

### Details

| Setting | What it does |
| --- | --- |
| Product label | A short label above the title: Product type, Product subtitle (the `descriptors.subtitle` metafield) or Key ingredient (the Active ingredient category metafield). |
| Text alignment, Title font, Title size | How the product name looks. |
| Price style | Regular, Mono (like a measurement) or Bold. |
| Show the sun next to the price | A small lit sun before the price. Products tagged `time:am` show a sun, `time:pm` a moon, both a half sun. See [Product tags](product-tags.md). |
| Accent the last word of product names | The last word of the name in the accent italic. |
| Price position | Below the title, or next to it. |
| Show vendor | The product vendor above the title. |
| Show when to use | Morning, evening and routine step from product tags. See [Product tags](product-tags.md). |
| Show product rating | Stars from your reviews app. |
| Show color swatches | Swatches for products with a color option linked to a color category metafield. |
| Carousel controls | Light line with the sun, Dashes, or Progress bar and counter. |
| Enable quick add | An add button on each card. Products with one variant go straight to the cart; products with options open the quick view to choose them. |
| Add button | **Wide**, centered under the photo, or **Round**, in the corner. |
| Show quick view button | An eye on the photo opens the product in a window with its images, options and description. |
| Quick view button position | Top right, Top left, or next to the add button. |

## Badges

| Setting | What it does |
| --- | --- |
| Badge shape | Label or Pill. |
| Best seller collection | Every product of this collection shows the best seller badge. |
| Best seller badge text | The text of that badge. |
| Badge style | Solid, or Glass with a dot. |
| Position | Top left, Top right or Bottom left of the photo. |
| Sale badge | Text ("Sale"), Percentage ("−16%") or Hidden. |
| Show sold out badge | A badge on products with no stock. |
| Low stock threshold | The product page shows the number of items left at or below this quantity. |

For any other badge, tag a product with `badge:` followed by the text, for example `badge:New formula`.

## Cart

| Setting | What it does |
| --- | --- |
| Cart type | **Drawer** opens a side panel when shoppers add a product; **Page** goes to the cart page. |
| Enable cart note | A note field for the order. |
| Free shipping threshold | Shows how far the cart is from free shipping, in your store currency. Match it to your shipping rates. Set 0 to hide. Hidden for shoppers paying in another currency. |
| Gift wrapping product | A product that represents gift wrapping. Shoppers add or remove it with one tick in the cart. |
| Show accelerated checkout buttons in cart drawer | Shop Pay, Apple Pay and other express buttons in the drawer. They always show on the cart page. |

## Search

| Setting | What it does |
| --- | --- |
| Enable predictive search | Suggests products, collections, pages and articles while shoppers type. |
| Show product prices | Prices in the suggestions. |

## Animations

| Setting | What it does |
| --- | --- |
| Reveal sections on scroll | Sections fade and rise into view. |
| Animate again when scrolling back | Sections play their entrance again each time they come back into view. |
| Hover effect | Lift, or None, for cards and buttons. |

Animations are off for shoppers who turn on reduced motion in their device settings.

## Social media

Add the full link to your accounts: Instagram, TikTok, Facebook, Pinterest, YouTube, X, Threads, Snapchat, Tumblr and Vimeo. The icons show in the footer and in the popup, where turned on.

## Currency format

**Show currency codes** adds the code to prices, for example "$38.00 USD". Cart and checkout prices always show currency codes.
