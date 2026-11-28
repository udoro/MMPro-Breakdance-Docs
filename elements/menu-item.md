# DWC Menu Item

A link in the menu, or in a **DWC Dropdown**. It goes inside a **DWC Nav** or a **DWC Dropdown**.

Turn on **Custom Link Content** to build the item from your own elements. See [Building the Header](../building-the-header.md#menu-items).

<!-- settings:start -->
## Content tab

### Link

| Setting | Default | What it does |
| --- | --- | --- |
| **Text** text field | `Link Item` | Shows when **Custom Link Content** is off. |
| **Link** link field | Empty | Shows when **Custom Link Content** is off. |
| **Custom Link Content** toggle | Off | Shows the child elements you add instead of Text and Link. Build the link inside it, for example a Container Link with an icon and text. |
| **Link Class** text field | Empty | Extra CSS class on the link. Example: `my-class`. Shows when **Custom Link Content** is off. |
| **Visibility** buttons | Always | Options: Always, Mobile only, Desktop only. |

### Badge

| Setting | Default | What it does |
| --- | --- | --- |
| **Text** text field | Empty | A small label next to the item. Empty = no badge. Example: `NEW`. |

### Relocation

| Setting | Default | What it does |
| --- | --- | --- |
| **Mode** dropdown | None | Moves this item out of the menu on mobile, for example a CTA that stays in the header next to the toggle. Options: None, Move to header on mobile, Move to a container on mobile, Move to mobile menu footer. |
| **Return To Menu Below** breakpoint dropdown | Empty | Below this breakpoint the item goes back into the mobile menu. Empty = it stays in the header. Shows when **Mode** is **Move to header on mobile**. |
| **Target Container** text field | Empty | The element the item moves into on mobile. Example: `#my-div or .my-class`. Shows when **Mode** is **Move to a container on mobile**. |
| **At Breakpoint** breakpoint dropdown | Empty | Empty = the DWC Nav mobile breakpoint. Shows when **Mode** is **Move to a container on mobile**. |

## Design tab

### Item

> Empty settings use the DWC Nav setting.

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | `var(--primary-clr)` (DWC Nav > Colors > Primary Color) |  |
| **Background** color picker | `initial` |  |
| **Hover Background** color picker | `hsl(from var(--primary-clr, crimson) h s l / 0.05)` |  |

### Badge

| Setting | Default | What it does |
| --- | --- | --- |
| **Font Size** size field | `0.75rem` |  |
| **Color** color picker | `#fff` |  |
| **Background** color picker | `#000` |  |
| **Radius** size field | `0.5em` |  |
| **Inline Padding** size field | `0.5em` | Left and right. |
| **Block Padding** size field | `0.1em` | Top and bottom. |
| **Gap** size field | `1em` | Space between the text and the badge. |
<!-- settings:end -->
