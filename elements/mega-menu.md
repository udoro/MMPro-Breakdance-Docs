# DWC Mega Menu

A menu item that opens a wide panel. It goes inside a **DWC Nav**. Add any Breakdance elements inside it: columns, images, buttons, a Posts List, or a **DWC Tabbed Nav**.

See [Mega Menus & Dropdowns](../mega-menus-and-dropdowns.md).

<!-- settings:start -->
## Content tab

### General

| Setting | Default | What it does |
| --- | --- | --- |
| **Text** text field | `Mega Menu` | The menu item text. |
| **Menu ID** text field | Empty | A fixed name for Open in Menu links (#menu=features). Empty = the Text. Example: `features`. |
| **Link Parent Item** toggle | Off | The text becomes a link to its own page. The arrow opens the dropdown. |
| **URL** link field | Empty | Shows when **Link Parent Item** is on. |
| **Open On** buttons | Hover or Click | Options: Hover or Click, Hover, Click. |
| **Visibility** buttons | Always | Options: Always, Mobile only, Desktop only. |

### Panel

> Empty settings use the DWC Nav setting.

| Setting | Default | What it does |
| --- | --- | --- |
| **Width** text field | Empty | A size in px, or the selector of an element to match its width. For full width, enter #dwc-header. Empty = the DWC Nav Mega Menu Width. Example: `1200px, #dwc-header or .class`. |
| **Inner Width** size field | `100%` | Maximum width of the content inside the panel. |
| **Content Alignment** buttons | Header Center | Header Center: the panel is centred on the header. Left, Center, Right: lines the panel up with its menu item. Options: Header Center, Left, Center, Right. |
| **Background** color picker | `var(--white, #fff)` |  |
| **Inline Padding** size field | `0px` | Space inside the panel, left and right of your content. Can be set per breakpoint. |
| **Block Padding** size field | `0px` | Space inside the panel, above and below your content. Can be set per breakpoint. |

### Mobile Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Submenu Reveal (mobile)** buttons | Default | Default: uses DWC Nav > Mobile Menu > Submenu Reveal. Options: Default, Accordion, Slide. |
| **Breakout** toggle | Off | On mobile, this mega menu opens from the header instead of inside the mobile menu. |
| **Fill Screen** toggle | Off | While the panel is open on mobile, it reaches the bottom of the screen. With Submenu Reveal: Slide it already does. Shows when **Breakout** is on. |

### Builder

| Setting | Default | What it does |
| --- | --- | --- |
| **Keep Open** toggle | Off | Keeps this panel open in the builder while you style the DWC Nav or other elements. Selecting the panel or anything in it already opens it. Builder only: no effect on the live site. |

## Design tab

### General

| Setting | Default | What it does |
| --- | --- | --- |
| **Content Layout** | Breakdance layout | Breakdance's own layout settings (direction, alignment, gap). |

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
