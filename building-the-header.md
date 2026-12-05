---
icon: sitemap
---

# Building the Header

## How the elements fit together

```
DWC Header                     the header, at the top level of the template
├── DWC Header Row             optional: a row above the menu row
├── DWC Menu Row               the row with the menu (one per header)
│   ├── DWC Logo
│   ├── DWC Nav                the menu
│   │   ├── DWC Menu Item      a link
│   │   ├── DWC Dropdown       a link list that opens under its item
│   │   │   ├── DWC Menu Item
│   │   │   └── DWC Dropdown   a dropdown inside a dropdown
│   │   └── DWC Mega Menu      a wide panel
│   │       └── any Breakdance elements
│   └── DWC Mobile Toggle      the menu button
└── DWC Header Row             optional: a row below the menu row
```

Breakdance only lets you drop an element where it fits:

| Element | Goes inside |
| --- | --- |
| DWC Header | The top level of a header template. Not inside a Section. |
| DWC Menu Row | DWC Header. Use one per header. |
| DWC Header Row | DWC Header, above or below the DWC Menu Row. |
| DWC Nav | DWC Menu Row (directly, or inside a Div in the row). |
| DWC Menu Item | DWC Nav or DWC Dropdown. |
| DWC Dropdown | DWC Nav or another DWC Dropdown. |
| DWC Mega Menu | DWC Nav. |
| DWC Logo, DWC Mobile Toggle | Anywhere in the header. Usually the DWC Menu Row. |
| DWC Tabbed Nav | A DWC Mega Menu, or anywhere on a page. See [Tabbed Navigation](tabbed-navigation.md). |

***

## Menu items

Select a **DWC Menu Item** and set its **Text** and **Link** in **Content > Link**.

* **A badge.** Type a short label, such as `NEW`, in **Content > Badge > Text**.
* **Your own content.** Turn on **Custom Link Content**, then add elements inside the menu item, for example a Container Link with an icon and text. The item shows what you add instead of Text and Link.
* **Desktop or mobile only.** Set **Visibility** to **Mobile only** or **Desktop only**.
* **Buttons at the end of the menu.** Select the **DWC Nav** and set **Content > CTA Buttons > Last Item Is Button**. The last 1, 2 or 3 items become buttons. Style them in **Design > CTA Buttons**.

### Move an item out of the menu on mobile

Use **Content > Relocation > Mode** on the menu item:

| Mode | What happens on mobile |
| --- | --- |
| **Move to header on mobile** | The item stays in the header, next to the menu button. Good for a "Book now" button. Set **Return To Menu Below** to send it back into the menu on small phones. |
| **Move to a container on mobile** | The item moves into the element you name in **Target Container**, for example `#mobile-actions`. |
| **Move to mobile menu footer** | The item moves to the bottom of the mobile menu. |

***

## Header rows

Add a **DWC Header Row** above or below the **DWC Menu Row** for a top bar (phone number, language links) or a second menu. Fill it with any Breakdance elements.

* Each row has its own **Background**, **Sticky Background** and **Overlay Background** in **Design > Row**.
* Choose which rows hide on scroll in **DWC Header > Content > Sticky**. See [Sticky & Overlay Header](sticky-and-overlay.md).
* The rows are numbered from the top: the first row is Row 1.

***

## The logo

Select the **DWC Logo**:

* **Content > Logo > Image** for an image, or **Or SVG Code** for an inline SVG. An inline SVG can change color when the page scrolls (**DWC Header > Design > Sticky/Overlay States > Logo Color**).
* **Design > Logo > Height** sets the height. Set a smaller height at the tablet and phone breakpoints if you like.

***

## Building in the builder

The menu opens on hover on your live site. In the builder, these help you edit:

| To | Do this |
| --- | --- |
| Edit a dropdown or mega menu | Select it, or anything inside it. It opens while it's selected. |
| Keep a panel open while you style the DWC Nav | Turn on **Content > Builder > Keep Open** on the DWC Dropdown or DWC Mega Menu. |
| See the mobile menu | Switch the builder to a tablet or phone breakpoint, then turn on **DWC Nav > Content > Mobile Menu > Preview Mobile Menu**. |
| Edit a light header over a dark site | Turn on **DWC Header > Content > Builder > Dark Mode**. |
| Preview Sticky, Overlay or Liquid Glass while you edit | Turn on **DWC Header > Content > Builder > Demo Content**. It adds a page you can scroll behind the header, in the builder only. |

These settings only change the builder. They do nothing on your live site.

A few things only run on the live site: **Stripe Style**, **Adaptive Height** and **Liquid Glass**. Check them in a browser.
