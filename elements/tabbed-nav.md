# DWC Tabbed Nav

Tabs, with each tab's content next to them. Use it inside a **DWC Mega Menu**, or on a page. It holds a **DWC Tab List** and, for a Tabbed Hero on a page, a **DWC Tab Hero**.

See [Tabbed Navigation](../tabbed-navigation.md).

<!-- settings:start -->
## Content tab

### Tabbed Hero

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | On a page: a hero section. Add a DWC Tab Hero inside this DWC Tabbed Nav for the hero content. In a header dropdown: a compact panel that shows only the tabs until one opens, no DWC Tab Hero needed. No tab is open at first, and a tab closes when the mouse leaves. |
| **Match Dropdown Width** toggle | Off | In your header, the menu item that opens this dropdown is as wide as the tab list. Shows when **Tabbed Hero > Enable** is on. |

### Behaviour

> Desktop. On mobile, tabs open with a tap.

| Setting | Default | What it does |
| --- | --- | --- |
| **Open Tabs On** buttons | Default | Default: follows Open On of the DWC Mega Menu this sits in. Options: Default, Hover, Click. |
| **Open First Tab** buttons | Yes | Shows the first tab when the menu opens. Options: Yes, No. Shows when **Tabbed Hero > Enable** is off. |
| **Open First Tab** buttons | No | Shows the first tab when the menu opens. Options: Yes, No. Shows when **Tabbed Hero > Enable** is on. |
| **Close On Mouse Out** buttons | No | Closes the open tab when the mouse leaves. Options: Yes, No. Shows when **Tabbed Hero > Enable** is off. |
| **Close On Mouse Out** buttons | Yes | Closes the open tab when the mouse leaves. Options: Yes, No. Shows when **Tabbed Hero > Enable** is on. |

### Mobile

| Setting | Default | What it does |
| --- | --- | --- |
| **Mobile Layout** buttons | Slide In | Slide In: a tab slides in with a back button. Accordion: tabs open in place. In a mega menu, tabs follow the menu's Submenu Reveal instead. Options: Slide In, Accordion. Shows when **Tabbed Hero > Enable** is off. |
| **Mobile Layout** buttons | Accordion | Slide In: a tab slides in with a back button. Accordion: tabs open in place. In a mega menu, tabs follow the menu's Submenu Reveal instead. Options: Slide In, Accordion. Shows when **Tabbed Hero > Enable** is on. |
| **Hero Position** buttons | Below Tabs | Where the hero sits on mobile. Options: Below Tabs, Above Tabs. Shows when **Tabbed Hero > Enable** is on. |
| **Back Text** buttons | Default | For tabs that slide in. Default: follows DWC Nav > Back Button > Back Text. Options: Default, Tab name, Custom. |
| **Custom Back Text** text field | `Back` | Shows when **Back Text** is **Custom**. |

## Design tab

### Layout

| Setting | Default | What it does |
| --- | --- | --- |
| **Tab List Align** buttons | Top | Where the tabs sit in the tab list. Options: Top, Center, Bottom. |
| **Fit Content** buttons | Off | The tab list is only as tall as its tabs. All levels: tabbed navs inside tabs too. Options: Off, First level, All levels. |
| **Tab List Width** size field | `15.625rem` |  |
| **Content Reveal** buttons | None | How a tab's content appears. Options: None, Fade in, Wipe. |

### Tab List

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `rgb(0 0 0 / 4%)` |  |
| **Inline Padding** size field | `0px` | Space left and right of the tab list on desktop. |
| **Mobile Inline Padding** size field | `0px` | Space left and right of the tab list in the mobile layout. |
| **Block Padding** size field | `1.75rem` |  |

### Tabs

> Desktop. In the mobile menu, tabs look like the menu's dropdown items.

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Font Size** size field | `0.875rem` |  |
| **Font Weight** text field | `500` | Takes 400 to 900. |
| **Inline Padding** size field | `var(--menu-item-inline-padding, 0.75rem)` (DWC Nav > Menu Items > Inline Padding) |  |
| **Block Padding** size field | `0.75rem` |  |
| **Radius** size field | `0px` |  |
| **Active Color** color picker | `var(--black, #000)` | The open tab, and a tab you hover. |
| **Active Background** color picker | `var(--white, #fff)` | Also the content background and the Bleed color, unless you set those. |

### Arrow & Icon

| Setting | Default | What it does |
| --- | --- | --- |
| **Arrow Color** color picker | `gray` |  |
| **Arrow Size** size field | `1rem` |  |
| **Icon Size** size field | `1.5rem` | The icon before a tab's name (DWC Tab > Label Icon). |
| **Icon Gap** size field | `0.75rem` |  |
| **Icon Color** color picker | `currentColor` | SVG icons that use the text color. Empty = the tab's text color. |

### Content

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--tab-list-item-active-bg)` (Tabs > Active Background) |  |
| **Padding** size field | `1.75rem` | Space around a tab's content on desktop. |
| **Mobile Padding** size field | `var(--tab-list-item-inline-padding)` (Tabs > Inline Padding) | Space around a tab's content in the mobile layout. |
| **Height** size field | `28.125rem` | Height of the tab area until the tabs have loaded. After that it fits the open tab. |
| **Width** size field | `100%` | Width of a tab's content. A Tabbed Hero uses 70%. |

### Divider

| Setting | Default | What it does |
| --- | --- | --- |
| **Divider** toggle | Off | A line between the tab list and the content. |
| **Color** color picker | `rgb(0 0 0 / 20%)` | Shows when **Divider** is on. |
| **Width** size field | `1px` | Shows when **Divider** is on. |
| **Inset** size field | `0px` | Space above and below the line. Shows when **Divider** is on. |

### Bleed

| Setting | Default | What it does |
| --- | --- | --- |
| **Bleed** toggle | On | The open tab's background runs into the content, so the two look joined. |
| **Background** color picker | `var(--tab-list-item-active-bg)` (Tabs > Active Background) | Empty = the tabs' Active Background. Shows when **Bleed** is on. |
| **Height** size field | `2.75rem` | Match it to your tab height. Shows when **Bleed** is on. |

### Mobile Back Button

> The back button of a tab that slides in on mobile (Content > Mobile > Slide In).

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--black, #000)` | Empty: in the menu, the DWC Nav back button color. On a page, the tabs' Active Color. |
| **Background** color picker | `var(--mobile-menu-bg)` (DWC Nav > Mobile Menu > Background) | Empty: in the menu, the mobile menu background. On a page, the tab content background. |
<!-- settings:end -->
