# DWC Header

The header itself. Add it at the top level of a Breakdance header template, not inside a Section. It holds a **DWC Menu Row** and, if you like, **DWC Header Rows** above or below it.

The sticky, overlay, Liquid Glass and skip link settings are here. See [Sticky & Overlay Header](../sticky-and-overlay.md).

<!-- settings:start -->
## Content tab

### Sticky

| Setting | Default | What it does |
| --- | --- | --- |
| **Sticky Header** toggle | Off | The header stays at the top of the screen while the page scrolls. |
| **Scroll Down Visibility** dropdown | Keep All Rows | Which header rows hide while scrolling down. Rows are the DWC Header Rows, top to bottom. Options: Keep All Rows, Hide Row 1, Hide Row 2, Hide Row 3, Show only Row 1, Show only Row 2, Show only Row 3, Hide All Rows. Shows when **Sticky Header** is on. |
| **Scroll Up Visibility** dropdown | Stay Hidden | What hidden rows do while scrolling up. Stay Hidden: they come back only at the top of the page. Show All Rows: they come back as soon as you scroll up, anywhere on the page. Options: Stay Hidden, Show All Rows, Show Row 1, Show Row 2, Show Row 3. Shows when **Sticky Header** is on. |
| **Scroll Visibility Distance** text field | `200px` | How far the page scrolls before rows hide or show. Example: `200px or 12rem`. Shows when **Sticky Header** is on. |

### Overlay

| Setting | Default | What it does |
| --- | --- | --- |
| **Overlay Header** toggle | Off | The header floats over the first section, for example for a transparent header over a hero. |
| **Overlay Header Mobile** toggle | Off | The same on mobile. |
| **See-Through on Mobile** toggle | On | The header rows keep their overlay background, blur or Liquid Glass on mobile. When off, every row turns solid (Header Background) when the menu slides in from the top. Default: On. Shows when **Overlay Header Mobile** is on. |
| **Offset Section Padding** toggle | Off | Adds top padding to the first section so the floating header does not cover its content. To skip a section, add the attribute data-no-padding to it. |

### Liquid Glass

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | A glass look that bends and refracts the page behind the header. Replaces the header Blur. |
| **Distortion** number field | `50` | Higher = stronger bending, like thicker glass. Shows when **Liquid Glass > Enable** is on. |
| **Surface Depth** number field | `5` | Rainbow edges. Higher = more color separation. Shows when **Liquid Glass > Enable** is on. |
| **Shininess** number field | `7` | Lower = sharper reflections. Higher = softer, frosted. Shows when **Liquid Glass > Enable** is on. |
| **Saturate** number field | `1.4` | 0 = grey, 1 = unchanged, above 1 = more vivid. Shows when **Liquid Glass > Enable** is on. |
| **Border Width** size field | `1px` | Shows when **Liquid Glass > Enable** is on. |
| **Border Style** dropdown | Solid | Options: Solid, Dashed, Dotted, Double, None. Shows when **Liquid Glass > Enable** is on. |
| **Border Color** color picker | `rgba(255, 255, 255, 0.3)` | Shows when **Liquid Glass > Enable** is on. |
| **Shadow** shadow | Soft glow and drop shadow | Default: a soft inner glow and a soft drop shadow. Replaces the Overlay Shadow. Remove it for no shadow. Shows when **Liquid Glass > Enable** is on. |

### Accessibility

| Setting | Default | What it does |
| --- | --- | --- |
| **Skip Link** toggle | On | A hidden "Skip to content" link that keyboard users reach first. |
| **Skip Links** list | 1 item | Where each skip link jumps to. Empty list = the main content is found automatically. Each item has: Target, Label. Shows when **Skip Link** is on. |

### Builder

| Setting | Default | What it does |
| --- | --- | --- |
| **Demo Content** toggle | Off | Shows a demo page behind the header, tall enough to scroll, to preview Sticky, Overlay, Blur and Liquid Glass. Builder only: no effect on the live site. |
| **Dark Mode** toggle | Off | Turns the demo page dark, or the canvas when Demo Content is off, so white menu items and logos are easy to see. Builder only: no effect on the live site. |

## Design tab

### Header

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--white, #fff)` |  |
| **Blur** size field | `10px` | Blurs the page behind the header (frosted glass). |
| **Inline Padding** size field | `1rem` | Can be set per breakpoint. |
| **Block Padding** size field | `0.5rem` | Can be set per breakpoint. |
| **Min Height** size field | `0px` | Can be set per breakpoint. |

### Sticky

| Setting | Default | What it does |
| --- | --- | --- |
| **Sticky Background** color picker | `var(--header-bg)` (Header > Background) | Header background once the page has scrolled. |
| **Scroll Margin** size field | `var(--dwc-header-div-height)` | Space kept above a section when an anchor link (#about) scrolls to it, so the sticky header does not cover it. |
| **Special Sticky/Overlay Styles** toggle | Off | Lets the header, menu items, logo and toggle use different colors before and after scrolling. Set them in Sticky/Overlay States. Needs Sticky Header. |

### Sticky/Overlay States

Shows when **Special Sticky/Overlay Styles** is on.

> Needs Sticky Header (Content > Sticky). To turn these off on one page, add the attribute data-no-overlay-style to a section on it.

#### Before Scrolling

> At the top of the page. Empty = the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Empty | Every header row. |
| **Text Color** color picker | Empty | Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. |
| **Menu Item Color** color picker | Empty | Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. |
| **Menu Item Hover Color** color picker | Empty |  |
| **SVG Color** color picker | Empty | SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. |
| **Logo Color** color picker | Empty | Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. |
| **Toggle Color** color picker | Empty | The mobile menu toggle and its label. |

#### Before Scrolling, Menu Open

> At the top of the page, while a dropdown is open or a menu item is hovered. Desktop only. Empty = the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Empty | Every header row. |
| **Text Color** color picker | Empty | Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. |
| **Menu Item Color** color picker | Empty | Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. |
| **Menu Item Hover Color** color picker | Empty |  |
| **SVG Color** color picker | Empty | SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. |
| **Logo Color** color picker | Empty | Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. |
| **Toggle Color** color picker | Empty | The mobile menu toggle and its label. |

#### After Scrolling

> Once the page has scrolled. Empty = the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Empty | Every header row. |
| **Text Color** color picker | Empty | Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. |
| **Menu Item Color** color picker | Empty | Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. |
| **Menu Item Hover Color** color picker | Empty |  |
| **SVG Color** color picker | Empty | SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. |
| **Logo Color** color picker | Empty | Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. |
| **Toggle Color** color picker | Empty | The mobile menu toggle and its label. |

#### After Scrolling, Menu Open

> Once the page has scrolled, while a dropdown is open or a menu item is hovered. Desktop only. Empty = the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Empty | Every header row. |
| **Text Color** color picker | Empty | Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. |
| **Menu Item Color** color picker | Empty | Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. |
| **Menu Item Hover Color** color picker | Empty |  |
| **SVG Color** color picker | Empty | SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. |
| **Logo Color** color picker | Empty | Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. |
| **Toggle Color** color picker | Empty | The mobile menu toggle and its label. |

#### Mobile Menu Open

> While the mobile menu is open, for example a solid header above it. Empty = the normal color.

| Setting | Default | What it does |
| --- | --- | --- |
| **Header Background** color picker | Empty | Every header row. |
| **Text Color** color picker | Empty | Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. |
| **SVG Color** color picker | Empty | SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. |
| **Logo Color** color picker | Empty | Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. |
| **Toggle Color** color picker | Empty | The mobile menu toggle and its label. |

### Overlay

> Used when Overlay Header is on (Content > Overlay).

| Setting | Default | What it does |
| --- | --- | --- |
| **All Rows** toggle | Off | Every header row gets the overlay look (width, radius, background, shadow, blur or Liquid Glass), not only the menu row. Remove Top Radius then applies to the first row. |
| **Space Between Rows** size field | `0px` | Space between the header rows. |
| **Merge Rows** toggle | Off | The rows become one card: rounded outer corners, one shadow and one piece of Liquid Glass. Needs All Rows and no Space Between Rows. Shows when **All Rows** is on and **Space Between Rows** is `0`. |
| **Width** size field | `100%` |  |
| **Background** color picker | `var(--header-bg)` (Header > Background) | Background before scrolling. Use a transparent color for a see-through header. |
| **Active Background** color picker | `var(--header-bg)` (Header > Background) | Background while a dropdown is open or a menu item is hovered. |
| **Radius** size field | `0px` |  |
| **Remove Top Radius** toggle | Off | Square top corners on the menu row, or with All Rows on the top row, for a header that touches the top of the screen. |
| **Inset Inline** size field | `0px` | Space between the header and the left and right screen edges. |
| **Inset Block Start** size field | `0px` | Space between the header and the top of the screen. |
| **Shadow** shadow | Soft drop shadow | Default: a soft drop shadow. Remove it for no shadow. With Liquid Glass on, the Liquid Glass Shadow replaces it. |
| **Section Offset Padding** size field | `clamp(10.3125rem, 11.1277rem + -2.7174vw, 8.75rem)` | Top padding added to the first section when Offset Section Padding is on. |

### Skip Link

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `#111` |  |
| **Hover Background** color picker | `#111` |  |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Font Size** size field | `1rem` |  |
| **Font Weight** text field | `600` | Takes 400 to 900. |
| **Inline Padding** size field | `1.25rem` | Left and right. |
| **Block Padding** size field | `0.75rem` | Top and bottom. |
| **Focus Outline** text field | `3px solid var(--primary, #4da3ff)` |  |
| **Shadow** shadow | `0 4px 16px rgba(0, 0, 0, 0.25)` |  |
<!-- settings:end -->
