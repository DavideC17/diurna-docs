---
title: Daylight
nav_order: 3
---

# Daylight: the light of the hour
{: .no_toc }

Daylight is what makes Lucerna different: the store takes the light of the visitor's local time. Product photos sit on backdrops lit like the sun at that moment (cool at dawn, bright at noon, warm at sunset, a soft lamp in the evening), their shadows turn and lengthen through the day, and the page can take a light tint of the hour. At night, the store can turn dark like a room lit by a lamp.

Everything on this page is in **Theme settings > Daylight**, **Colors of the day** and **Product of the hour**.

1. TOC
{:toc}

## How the hour is chosen

Lucerna reads the time on the visitor's device: a shopper in Milan at 8:00 and one in New York at 2:00 see the same store in different light. Nothing is sent to a server and nothing is stored.

The line under the header shows a small sun at the visitor's time. When **Let visitors drag the sun** is on (Header section), visitors can drag the sun along the line, or use the arrow keys, to see the store at another hour; **Back to now** brings the real time back.

The time also chooses the content of sections that change with the day: the hero, the routine and the product of the hour show their **morning** content from 04:00 to 14:59 and their **evening** content from 15:00.

## Daylight settings

| Setting | What it does |
| --- | --- |
| Light | **Follow the visitor's local time** (default). **Always morning**, **Always noon**, **Always sunset** or **Always evening lamp** fix one light for everyone. **Off** shows neutral backdrops with no light. |
| Light intensity | How strong the light on the backdrops is. |
| Shadows follow the sun | On: the shadows of the products turn and lengthen with the hour. Off: they stay straight under the products at every hour. |
| Shadow strength | How dark the shadows of the products are, on every page. 0% hides them. |
| Page takes the light of the hour | Light color schemes take a cool tint at dawn and a warm one at sunset. The tints are set in [Colors of the day](#colors-of-the-day). |
| Dark page at night | From 20:45 to 05:45 the light color schemes turn dark, like a room lit by a lamp. Add a light logo in the header for the night. |
| Night colors | The color scheme the light schemes take at night. Edit it in **Theme settings > Colors** to change the night palette. |
| Product backdrops at night | **Lit** backdrops stay light and warm, like shop windows at night, and suit photos on a white background. **Dark** backdrops suit photos on a transparent background (PNG). |
| Product photo edges | **Sharp** shows photos as they are, best for PNG cut-outs. **Soft** fades the edges of photos shot on a backdrop so the backdrop melts into the light. **Automatic** does it for JPG photos only. |
| Cast product-shaped shadows | A shadow shaped like the product, which turns with the light. Needs PNG photos on a transparent background; with photos on white, keep it off and a soft shadow under the product is used instead. |
| Product reflections | Products stand on the backdrop and reflect softly on it, a little more at night. Needs PNG photos. |
| Day rail on the home page | On large screens, a line at the left edge of the home page with a sun that moves down as visitors scroll, so the home reads as one day. |

{: .tip }
If your product photos have a white background, the safest setup is: **Product backdrops at night** set to **Lit**, **Product photo edges** set to **Automatic**, **Cast product-shaped shadows** and **Product reflections** off, and **Blend product photos with backdrop** on in **Product cards**.

## Colors of the day

Each moment of the day has its own colors, and the hours in between blend them. Clear a color to go back to the original one.

| Moment | Colors |
| --- | --- |
| Dawn, around 6:00 | Light on products, Page tint, Accent |
| Morning, around 9:00 | Light on products, Page tint, Accent |
| Noon, around 13:00 | Light on products, Page tint, Accent |
| Afternoon, around 16:00 | Light on products, Page tint, Accent |
| Sunset, around 19:00 | Light on products, Page tint, Accent |
| Night, 21:00 to 5:00 | Light on products, Accent (used while the page is dark at night) |

- **Light on products** is the glow behind product photos and the lit details, such as the sun next to prices.
- **Page tint** is the shade the light color schemes take. **Page tint strength** sets how strongly; 100% is the original strength.
- **Accent** colors the italic words in headings and small lit lines. Turn it off with **Italic words in headings take the color of the hour** in **Theme settings > Typography**.

## Product of the hour

Choose a **Morning product** and an **Evening product** once. Lucerna shows the one that fits the visitor's hour (the morning product by day, the evening product after 15:00) in:

- the lit frame of the [Daylight hero](sections/media.md#daylight-hero) (when the hero has no Product at an hour blocks);
- the [Product of the hour](sections/products.md#product-of-the-hour) section, when its own products are empty;
- the cart, when **Suggest it in the cart** is on, until the shopper adds it.

## Color schemes and the night

Daylight tints and darkens only the **light** color schemes. Dark schemes, such as a dark footer or a dark section, stay as they are at every hour. At night, a light scheme takes the colors of the **Night colors** scheme, so you control the night palette in one place.

## Reduced motion and performance

The light is drawn with CSS: no extra images are loaded. Shadows and tints change smoothly as the hour moves, and for visitors who turn on reduced motion the light still follows the hour, without movement. Decorative loops, such as the sweep of light on a photo, pause while their section is off screen.
