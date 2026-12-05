---
icon: arrows-up-to-line
---

# Sticky & Overlay Header

All of these are on the **DWC Header**.

***

## Sticky header

Turn on **Content > Sticky > Sticky Header**. The header stays at the top of the screen while the page scrolls.

With more than one row, you can hide rows while scrolling down and bring them back while scrolling up:

| Setting | Options |
| --- | --- |
| **Scroll Down Visibility** | **Keep All Rows**, **Hide Row 1** (or 2, 3), **Show only Row 1** (or 2, 3), **Hide All Rows** |
| **Scroll Up Visibility** | **Stay Hidden** (hidden rows come back at the top of the page), **Show All Rows** (they come back as soon as you scroll up), **Show Row 1** (or 2, 3) |
| **Scroll Visibility Distance** | How far the page scrolls before rows hide or show. Default `200px`. |

Rows count from the top. With a top bar above the menu row, the top bar is Row 1 and the menu row is Row 2.

**Design > Sticky > Sticky Background** sets the background once the page has scrolled. Each row has its own in **Design > Row**.

**Design > Sticky > Scroll Margin** keeps space above a section when a link like `#about` scrolls to it, so the header doesn't cover it.

***

## Overlay header

Turn on **Content > Overlay > Overlay Header**. The header floats over the first section of the page, for example a transparent header over a hero image.

* **Overlay Header Mobile**: the same on mobile.
* **Offset Section Padding**: adds top padding to the first section, so the header doesn't cover its content. To skip a section, add the attribute `data-no-padding` to it (**Advanced > Attributes** in Breakdance).

Style it in **Design > Overlay**: width, background, radius, inset and shadow. With an inset and a radius, the header floats as a rounded bar.

***

## Different colors before and after scrolling

A transparent header over a dark hero often needs white text, then dark text once it turns white on scroll.

1. Turn on **Sticky Header**.
2. Turn on **Design > Sticky > Special Sticky/Overlay Styles**.
3. Open **Design > Sticky/Overlay States** and set colors for each state:

| State | When |
| --- | --- |
| **Before Scrolling** | At the top of the page. |
| **Before Scrolling, Menu Open** | At the top, while a dropdown is open. |
| **After Scrolling** | Once the page has scrolled. |
| **After Scrolling, Menu Open** | Scrolled, while a dropdown is open. |
| **Mobile Menu Open** | While the mobile menu is open. |

Each state has **Header Background**, **Text Color**, **SVG Color**, **Logo Color** and **Toggle Color**. All but **Mobile Menu Open** also have **Menu Item Color** and **Menu Item Hover Color**. **Logo Color** works with an SVG logo (**DWC Logo > Or SVG Code**).

***

## Liquid Glass

Turn on **Content > Liquid Glass > Enable** for a glass look that bends and refracts the page behind the header. It replaces the header **Blur**.

Adjust **Distortion**, **Surface Depth**, **Shininess** and **Saturate** until it looks right. Liquid Glass only shows on the live site, so check it in a browser.

***

## Skip link

**Content > Accessibility > Skip Link** is on by default. Keyboard users get a "Skip to Content" link as the first thing on the page. It's hidden until they press Tab.

Add more links in **Skip Links**, for example one to your footer.
