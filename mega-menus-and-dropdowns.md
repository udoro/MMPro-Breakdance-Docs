---
icon: table-columns
---

# Mega Menus & Dropdowns

## Dropdown or mega menu?

| | DWC Dropdown | DWC Mega Menu |
| --- | --- | --- |
| Holds | DWC Menu Items and more DWC Dropdowns | Any Breakdance elements |
| Width | Narrow, set per dropdown | Wide: a size, or the width of another element |
| Use it for | A short list of links | Columns, images, buttons, posts, Tabbed Navigation |

***

## Mega menus

1. Add a **DWC Mega Menu** inside the **DWC Nav**.
2. Set its **Text** in **Content > General**.
3. Add Breakdance elements inside it: Columns, Headings, Text Links, Images, a Posts List, anything.

Lay out the content with **Design > Content Layout**, the same layout settings as a Breakdance Div: direction, alignment, gap and wrapping.

### Width

Set the width in **Content > Panel > Width**:

| Width | What you get |
| --- | --- |
| Empty | The width set on the DWC Nav (**Design > Mega Menus**). |
| `1200px` | A panel 1200px wide. It never gets wider than the screen. |
| `#dwc-header` | The full width of your header. |
| `.my-class` | The width of the element with that class. |

**Inner Width** limits the content inside the panel. For example, a full-width panel with an Inner Width of `1200px` keeps your columns in the middle.

**Content Alignment** sets where the panel opens: **Header Center** (centered on the header), or lined up with the **Left**, **Center** or **Right** of its menu item.

***

## Dropdowns

1. Add a **DWC Dropdown** inside the **DWC Nav**.
2. Set its **Text** in **Content > General**.
3. Add **DWC Menu Items** inside it. For a second level, add another **DWC Dropdown** inside it.

Set the width and alignment in **Content > Panel**.

### Dropdowns inside dropdowns

* **Equal Heights** on the outer dropdown gives every dropdown inside it the same height, so they line up. Turn on **Exclude From Equal Height** on one that should keep its own height.
* Nested dropdowns line up with the whole menu. Turn on **Parent Relative** on a dropdown to open it right next to its item instead. To do this for every dropdown, turn on **DWC Nav > Content > Dropdown Behaviour > Parent-Relative Nested Dropdown**.
* When there isn't room on the right, a nested dropdown opens on the left.

***

## Settings for both

| Setting | Where | What it does |
| --- | --- | --- |
| **Open On** | Content > General | **Hover or Click**, **Hover** only, or **Click** only. |
| **Link Parent Item** | Content > General | The text links to its own page. The arrow still opens the panel. |
| **Menu ID** | Content > General | A fixed name for [Open in Menu](open-in-menu.md) links. |
| **Visibility** | Content > General | Show the item always, on mobile only or on desktop only. |
| **Submenu Reveal (mobile)** | Content > Mobile Behaviour | **Slide** or **Accordion** for this item. **Default** uses the DWC Nav setting. |
| **Appearance** | Design > Appearance | **Text**, a **Button**, or a round **Icon** (for a search or cart icon). |
| **No Arrow** / **Custom Arrow Icon** | Design > Arrow | Hide the arrow, or use your own icon. |

***

## Styling every panel at once

Select the **DWC Nav** and use its Design tab:

* **Dropdowns**: background, padding, shadow, radius and border of every panel.
* **Nested Dropdowns** and **Nested Dropdown Items**: the second level and below.
* **Mega Menus**: the width and inner width of every mega menu.
* **Backdrop**: the shaded layer behind an open menu. Change its color and blur, or hide it.
* **Dropdown Animation**: the colors for **Stripe Style** and **Adaptive Height** (turned on in **Content > Dropdown Animation**).

A setting on one DWC Dropdown or DWC Mega Menu wins over the DWC Nav setting.

### Stripe Style and Adaptive Height

Turn one on in **DWC Nav > Content > Dropdown Animation**:

* **Stripe Style**: moving from one mega menu to the next, the panel slides and resizes instead of closing and opening.
* **Adaptive Height**: the panel background grows or shrinks to the next menu's height.

They only run on the live site, so check them in a browser.
