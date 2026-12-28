---
title: Skincare and routines
parent: Sections
nav_order: 3
---

# Skincare and routines
{: .no_toc }

These sections answer the questions shoppers ask before buying a formula: what to use for their concern, when, in which order, how strong it is and how long it lasts. They work for skincare, haircare, supplements and any product used on a schedule. Every section is filled in from the theme editor; none needs an app.

1. TOC
{:toc}

## Routine

The morning and evening routines, step by step, with the products to buy. The routine that matches the visitor's time opens first.

| Setting | What it does |
| --- | --- |
| Label, Heading, Text | The heading of the section. |
| Open the routine that matches the visitor's time | The morning routine from 04:00 to 14:59, the evening one from 15:00. |
| Show the day ruler | A ruler of the day above the steps. |
| Image beside the morning routine, Image beside the evening routine | Photos on the left of the steps. With one image only, it is used for both. |
| Products | **Product only** (best with PNG photos: the product floats with the shadow of the hour) or **On a card**. |
| Morning: Title, Time, Duration | The name, start time (24-hour, for example 07:00) and minutes of the morning routine. |
| Evening: Title, Time, Duration | The same for the evening. |

Add one **Step** block per product, with its **Time of day** (Morning or Evening), the **Product** and **How to use** (for example "½ dropper"). Steps are numbered in the order of the blocks.

## Routine quiz

Three questions that lead to a morning and an evening product. You write the questions and the answers, and decide which products each answer leads to.

How it works:

- **Question 2** asks for the concern. Its answers are the **Concern** of your **Solution** blocks, each listed once.
- **Question 1** and **Question 3** (for example skin type and how sensitive the skin is) are optional. Write their answers separated by commas. Leave a question empty to skip it.
- Each **Solution** block answers one concern, with a **Morning product**, an **Evening product**, a **Result line** and an optional **Tip**. To keep a solution for some answers only, copy those answers into **Only for these answers to question 1** or **question 3**.
- The quiz shows the solution that fits the most answers. Add one solution per concern with no restrictions, so every combination of answers has a result.

In the theme editor, a note under the quiz lists answers that no solution uses and combinations of answers with no solution, so you can fix them before publishing.

| Setting | What it does |
| --- | --- |
| Label, Heading, Text | The introduction. |
| Question 1, Answers; Question 2; Question 3, Answers | The questions. |
| Morning time, Evening time | The hours shown next to the two products of the result. |

## Concern finder

Shoppers pick a concern (for example dullness, breakouts, fine lines) and see the product for it, with a short answer and when to use it. Add one **Concern** block per concern.

| Setting | What it does |
| --- | --- |
| Label, Heading, Text | The heading of the section. |
| Layout | **Index**: the concerns as a list beside the product. **Centered**: the concerns above, the product in the middle. |
| Show product rating, Show when to use it, Show "See the details" link, Show add to cart button | Details of the product. |
| Move through the concerns by itself, Change every | While the section is in view; it stops when the visitor points at or picks a concern. |

Each **Concern** block has the **Concern**, the **Product**, a **Short answer** (one sentence, shown large in italics), **How to use it**, a **Key active** (for example Retinal 0.1%) and **Visible in** (for example 4 weeks). **Show** chooses what appears: the product, a photo, or a before and after slider with its own images and labels.

## Sundial

A day told by your products: as visitors scroll, the sky passes from dawn to night and each product appears at its hour. Add one **Step** block per hour, in order from morning to night, with a **Time** (such as 07:00), a **Heading**, a **Text**, a **Product** and an optional **Product image** (a PNG on a transparent background).

| Setting | What it does |
| --- | --- |
| Layout | **Continuous scroll, clock in the middle** or **Held page, a day passes**: the page stops while the steps change. |
| Label, Heading, Show the clock, Hint | The heading and the clock. On phones, the clock waits at the bottom and each product rises into the middle. |
| Scroll length per step | How far visitors scroll for each step, as a share of the screen height. |
| Text position | Left or Right. |
| Product size, Show step progress, Show price and product link, Show lamp glow | Details of each step. |
| Sky at dawn, Sky at sunset, Sky at night | The colors of the sky. Text turns light by itself when the sky gets dark. |

## Layering

The order to apply products, from the thinnest texture to the thickest, with the time to wait between layers. Add one **Layer** block per product, with a **Short name**, the **Texture** (Water-light, Serum, Fluid, Cream, Oil or Sunscreen), a **Note** and a **Wait time** (for example "Wait 1 min").

## Skin week

A week planner for actives that are not used every day, such as exfoliants and retinoids. Add one **Ritual** block per product, choose its **Time of day** (Morning, Evening, or both) and tick the **Days**. A **Note** gives short advice, for example how to start.

| Setting | What it does |
| --- | --- |
| Week starts on | Monday or Sunday. |
| Highlight today | Marks today with the visitor's local date. |
| Show add to cart | A button for each product. |

## Strength scale

Several strengths of one active (for example Vitamin C 10%, 15% and 20%) on a ruler, so shoppers choose the right one. Set the **Active ingredient**, the **Unit** and where the ruler ends (**Ruler ends at**; leave empty to end at the strongest level), then add one **Strength** block per product with its **Strength** (number only), a **Short name** and a **Note**.

## Formula sheet

The actives of one product drawn to scale, with what it pairs with in a routine and how long a pack lasts. On product pages, leave **Product** empty to use the product of the page.

| Setting | What it does |
| --- | --- |
| Product, Show product image, Show price and product link | The product. |
| Label, Heading, Text | Heading and text. Leave them empty to use the product title and subtitle. |
| Unit, Scale maximum | The unit of the actives (% for skincare, mg for supplements) and the amount the bars are drawn against. |
| Previous step, Next step | The products used before and after it. |
| Pack size, Pack unit, Amount per use, Uses per day | How long a pack lasts. A product tag like `dose:0.5` replaces the amount per use for that product. |

Add **Active ingredient** blocks (a name and an amount) and **Row** blocks (a label and a text, for example skin type or texture). Or tag each product with its actives, for example `formula:Vitamin C=15`, so one section shows the right actives on every product page. See [Product tags](../product-tags.md).

## Refill calculator

Shoppers enter when they opened a product and see when it runs out and when to reorder, by pack size.

| Setting | What it does |
| --- | --- |
| Label, Heading, Text | The heading of the section. |
| Product | On product pages, the product of the page is used when empty. Without Size blocks, the sizes come from the variants' unit price measurement (for example 30 ml). |
| Unit, Amount per use, Dose label | The amount used each time, in the pack unit. A product tag like `dose:0.5` replaces it for that product. |
| Delivery time | Days needed to receive an order. The reorder date comes this many days before the product runs out. |

Add one **Size** block per pack size, with a **Label** that matches the variant name (for example 30 ml), so that size can be added to the cart, and the **Amount** in the unit of the dose.

## Dose dial

The doses of a day on a clock, for supplements or treatments taken at set times. A hand shows the visitor's time and marks the next dose.

| Setting | What it does |
| --- | --- |
| Product | Used for the price per day. On product pages, the product of the page is used when empty. |
| Servings in a container, Serving name, Serving name for one | For example 60 capsules; "capsules" and "capsule". |
| Show the current time | The hand at the visitor's time. |

Add one **Dose** block per dose, with a **Time** (24-hour, for example 08:00), the number of **Servings**, a **Title**, a **Note** and, optionally, a **Product** for a dose of another product.

## Active pairing

Shoppers pick two actives and see whether they can be used together. Add one **Pair** block per combination, with the **First active**, the **Second active**, the **Advice** (Use together, Morning and evening, Different nights or Keep apart), a **Reason** and an optional **Product**. Write each active the same way in every pair, so the two lists of choices match. **Text for pairs without advice** is shown when a shopper picks two actives with no pair yet.

## Ingredient orbit

Your key ingredients floating around a product, each with its percentage and what it does. Choose the **Product** at the centre (a PNG on a transparent background) or an **Image**, the **Glow intensity** and the **Floating speed**. Add one **Ingredient** block per ingredient, with its **Ingredient name**, **Percentage**, **Found in**, **Text**, and a **Shape** (Sphere, Drop or Capsule) in a **Colour**, or an **Image** (a PNG on a transparent background) that replaces the shape.

## Texture under the light

A close-up of the texture with the light following the pointer (on touch screens, the light of the hour), and notes on how it feels.

| Setting | What it does |
| --- | --- |
| Image, Show image on the right | A close-up of the texture works best, for example a swatch of cream. |
| Label, Heading, Text | The text beside it. |
| Product | On product pages, leave empty to use the product of the page. Its notes come from product tags like `texture:Finish=Satin`. Products without notes hide the section. |
| Show light readout | The angle of the light, like a measurement. |

You can also add **Texture note** blocks, each with a **Label** and a **Value**.

## Before and after

A slider between two photos, with results beside or above.

| Setting | What it does |
| --- | --- |
| Layout | Text beside the photos, or Text above the photos. |
| Label, Heading, Text, Note | The text. Use **Note** to say how and when the photos were taken. |
| Product | Adds a link to the product. On product pages, leave empty to use the product of the page. |
| Before image, Before label, After image, After label | The two photos. On product pages, leave both images empty to use the product photos whose alt text contains the before or the after label. |
| Starting position | Where the slider starts. |

Add **Result** blocks with a **Share of participants** (such as 94%, it counts up when it appears), a **Text** and an optional close-up **Image**. Use real, unretouched photos and results you can prove.

## Results

Clinical or customer results, with reviews moving beside them.

| Setting | What it does |
| --- | --- |
| Label, Heading, Text, Product | The heading and the product tested. |
| Study note | Who took part, how long and how results were measured. Show only results you can prove. |
| Seconds per review, Reviews move, Reviews per row on desktop | How the reviews move: by themselves, or with arrows. |

Add **Result** blocks (a share of participants and a statement) and **Quote** blocks (a quote, its author, an author detail such as skin type and age, and a product).
