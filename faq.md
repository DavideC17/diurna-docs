---
title: FAQ
nav_order: 13
---

# Frequently asked questions
{: .no_toc }

1. TOC
{:toc}

## Setup

### Can I try Lucerna before buying it?

Yes. In the Shopify Theme Store, choose **Try theme**: Lucerna is added to your theme library, where you can customize it with your own products. You buy it only when you want to publish it.

### How do I change a text such as "Add to cart"?

In your Shopify admin, go to **Online Store > Themes**, open the **...** menu next to Lucerna and choose **Edit default theme content**. Search for the text and type your own.

### Does Lucerna work with apps?

Yes. Apps add their own blocks to sections, such as review stars or subscription options on the product page, and some add app embeds, which you turn on in the theme editor under **App embeds**.

### Which languages does Lucerna support?

The storefront text is translated into English, French, German, Italian, Portuguese (Brazil) and Spanish, and the theme editor into the same languages. To sell in several languages, add them in **Settings > Languages**, and turn on the language selector in the header or footer.

### Why doesn't the country/region or language selector show?

The selectors show only when you sell in more than one country or region (**Settings > Markets**) or have more than one published language (**Settings > Languages**), and when they are turned on in the header or footer settings.

## The light of the hour

### My store looks different from the demo. Why?

Lucerna follows the visitor's local time, so the demo you saw in the evening is darker and warmer than the same store at noon. Drag the sun under the header to check every hour, or fix one light for everyone with **Theme settings > Daylight > Light**.

### Can I turn the light of the hour off?

Yes. In **Theme settings > Daylight**, set **Light** to **Off** for neutral backdrops, or to one moment, such as **Always noon**, for the same light at every hour. Turn off **Page takes the light of the hour** and **Dark page at night** to keep your color schemes as they are.

### My logo disappears at night or over the hero. What do I do?

Dark logos don't show on dark backgrounds. In the header settings, add a light version of your logo in **Logo over the image**: Lucerna uses it over the transparent header and at night. Give it the same size and framing as the main logo.

### My product photos have a white background. Will they look right?

Yes. Turn on **Blend product photos with backdrop** in **Theme settings > Product cards**, set **Product backdrops at night** to **Lit** and keep **Cast product-shaped shadows** and **Product reflections** off in **Theme settings > Daylight**. Photos on a transparent background (PNG) give the strongest effect, with shadows shaped like the product.

### Does the light slow down my store?

No. The light is drawn with CSS from a few colors; no extra images are loaded. Decorative movement pauses while its section is off screen, and stops for visitors who prefer reduced motion.

## Products and collections

### How do I show "AM", "PM" and the routine step on products?

Add product tags such as `time:am`, `time:pm` and `step:2`. See [Product tags](product-tags.md).

### Why don't filters show on my collection?

Check that **Enable filtering** is on in the Product grid section, and that the filters are set up in the Shopify Search & Discovery app. A filter shows only when the products of the collection have values for it.

### Why don't star ratings show?

Ratings come from your reviews app. Check that the app saves ratings to Shopify's standard product rating metafields, then turn on the **Product rating** block, or **Show product rating** in **Theme settings > Product cards**.

### Why don't color swatches show?

Swatches need the color option to be connected to the Color category metafield, with a color or image for each value. Then check that **Show color swatches** is on in the Variant picker block and in **Theme settings > Product cards**.

### A section is missing on some product pages. Why?

Sections such as Before and after, Formula sheet and Texture under the light read the product of the page, and hide on products that don't have the photos or tags they need. See [Sections under the product](product-page.md#sections-under-the-product).

### The routine quiz shows a note in the theme editor. What does it mean?

The note lists answers that no solution uses and answer combinations with no solution. Add a solution for each, or a solution with no restrictions for that concern. See [Routine quiz](sections/skincare.md#routine-quiz). Shoppers never see the note.

## Selling

### Does Lucerna support subscriptions?

Yes. With Shopify Subscriptions or another subscription app, the Buy buttons block shows one-time purchase and subscribe options with their prices, and the cart shows the plan chosen. See [Subscriptions](product-page.md#subscriptions).

### Can I make claims about results?

Show only results you can prove. The Results and Before and after sections have a note field to say who took part, for how long and how results were measured. Check the advertising rules for cosmetics or supplements in the countries you sell to.

### Where does the newsletter signup go?

Signups from the footer, the Newsletter section and the popup are saved as customers who accept marketing, in **Customers** in your admin. Email apps such as Shopify Email use them.
