# DWC Dropdown

A menu item that opens a list of links. It goes inside a **DWC Nav**, or inside another **DWC Dropdown** for a second level. Add **DWC Menu Items** and **DWC Dropdowns** inside it.

See [Mega Menus & Dropdowns](../mega-menus-and-dropdowns.md).

<!-- settings:start -->
## Content tab

### General

| Setting | Default | What it does |
| --- | --- | --- |
| **Text** text field | `Dropdown` | The menu item text. |
| **Menu ID** text field | Empty | A fixed name for Open in Menu links (#menu=features). Empty = the Text. Example: `features`. |
| **Link Parent Item** toggle | Off | The text becomes a link to its own page. The arrow opens the dropdown. |
| **URL** link field | Empty | Shows when **Link Parent Item** is on. |
| **Open On** buttons | Hover or Click | Options: Hover or Click, Hover, Click. |
| **Visibility** buttons | Always | Options: Always, Mobile only, Desktop only. |

### WordPress Menu

| Setting | Default | What it does |
| --- | --- | --- |
| **Use WordPress Menu** toggle | Off | Adds the items of a WordPress menu (Appearance > Menus) to this dropdown, next to the elements added here. |
| **Menu** dropdown | Empty | A menu from Appearance > Menus. Sub-menus become dropdowns, at any depth. Shows when **Use WordPress Menu** is on. |
| **Position** buttons | Before | Where the WordPress menu items go: before or after the elements added here. Options: Before, After. Shows when **Use WordPress Menu** is on and **Menu** has a value. |

### Panel

> Empty settings use the DWC Nav setting.

| Setting | Default | What it does |
| --- | --- | --- |
| **Width** size field | `200px` |  |
| **Content Alignment** buttons | Left | Lines the panel up with the left edge, centre or right edge of its menu item. Options: Left, Center, Right. |
| **Background** color picker | `var(--white, #fff)` |  |
| **Inline Padding** size field | `min(calc(var(--dropdown-item-radius) / 3), 0.5em)` | Can be set per breakpoint. |
| **Block Padding** size field | `var(--dropdown-content-inline-padding)` (Panel > Inline Padding) | Can be set per breakpoint. |

### Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Equal Heights** toggle | Off | All nested dropdowns inside this one get the same height. |
| **Exclude From Equal Height** toggle | Off | This dropdown keeps its own height when its parent uses Equal Heights. |
| **Parent Relative** toggle | Off | This dropdown opens next to its item instead of lining up with the whole menu. |

### Mobile Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Submenu Reveal (mobile)** buttons | Default | Default: uses DWC Nav > Mobile Menu > Submenu Reveal. Options: Default, Accordion, Slide. |

### Builder

| Setting | Default | What it does |
| --- | --- | --- |
| **Keep Open** toggle | Off | Keeps this panel open in the builder while you style the DWC Nav or other elements. Selecting the panel or anything in it already opens it. Builder only: no effect on the live site. |

## Design tab

### Arrow

| Setting | Default | What it does |
| --- | --- | --- |
| **No Arrow** toggle | Off |  |
| **Custom Arrow Icon** icon picker | Empty | Replaces the down arrow. Shows when **No Arrow** is off. |

### Appearance

| Setting | Default | What it does |
| --- | --- | --- |
| **Appearance** buttons | Text | Button: a pill with the text. Icon: a round icon, for example a search or cart icon. Both sit at the end of the menu. Options: Text, Button, Icon. |

#### Button

Shows when **Appearance** is **Button**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--black, #000)` |  |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Radius** size field | `50vw` |  |
| **Inline Padding** size field | `1.5rem` |  |
| **Block Padding** size field | `1rem` |  |
| **Width On Mobile** size field | `200px` | The button width in the mobile menu. |

#### Icon

Shows when **Appearance** is **Icon**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Icon** icon picker | Empty | The icon in the round button, for example a search or bag icon. Empty = the Custom Arrow Icon (Design > Arrow), else a down arrow. |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Background** color picker | `var(--black, #000)` |  |
| **Icon Color** color picker | `var(--white, #fff)` |  |
| **Icon Hover Color** color picker | `var(--white, #fff)` |  |
| **Icon Size** size field | `0.875rem` |  |
| **Button Diameter** size field | `2.8125rem` | The width and height of the round button. |
| **Radius** size field | `50vw` |  |
<!-- settings:end -->
