# DWC Nav

The menu. It goes inside the **DWC Menu Row** and holds **DWC Menu Items**, **DWC Dropdowns** and **DWC Mega Menus**.

Most settings for the whole menu are here: the mobile menu, Offcanvas Mode, dropdown behaviour, and the styles of every menu item and panel. A setting on one DWC Dropdown or DWC Mega Menu wins over the DWC Nav setting.

<!-- settings:start -->
## Content tab

### WordPress Menu

| Setting | Default | What it does |
| --- | --- | --- |
| **Use WordPress Menu** toggle | Off | Adds the items of a WordPress menu (Appearance > Menus) to this menu, next to the elements added here. |
| **Menu** dropdown | Empty | A menu from Appearance > Menus. Sub-menus become dropdowns, at any depth. Shows when **Use WordPress Menu** is on. |
| **Position** buttons | Before | Where the WordPress menu items go: before or after the elements added here. Options: Before, After. Shows when **Use WordPress Menu** is on and **Menu** has a value. |

### Mobile Menu

| Setting | Default | What it does |
| --- | --- | --- |
| **Preview Mobile Menu** toggle | Off | Shows the mobile menu open at mobile breakpoints in the builder. Builder only: no effect on the live site. |
| **Mobile Menu From** breakpoint dropdown | Tablet Landscape | At this breakpoint and below, the menu becomes the mobile menu. |
| **Slide In Direction** dropdown | Right | Options: Right, Left, Top, Bottom, Right Top, Right Bottom, Expand Down (from Header). |
| **Submenu Reveal** buttons | Slide | Slide: a submenu slides in as a new panel. Accordion: it opens below its item. Tabbed Navs in mega menus follow this too. Options: Slide, Accordion. |
| **Fade Items On Slide** toggle | Off | The items fade out as a submenu slides in. Shows when **Submenu Reveal** is not **Accordion**. |
| **Fade Header Items While Open** toggle | Off | While the mobile menu is open, the logo and the items moved into the header (Relocation or Breakout) fade out. The toggle stays. |
| **Fade In Items** toggle | Off | The menu items fade in one after another as the mobile menu opens. |
| **Fullscreen Mobile Menu** toggle | Off | The mobile menu covers the whole screen, above the header. |
| **Transparent Mobile Top** toggle | On | The top bar of the mobile menu (close button) has no background. Shows when **Fullscreen Mobile Menu** is off. |
| **Mobile Logo** media field | Empty | Shown at the top of the fullscreen mobile menu. Empty = a copy of the DWC Logo. |
| **Hide Mobile Logo In Fullscreen** toggle | Off | Hides the logo at the top of the fullscreen mobile menu. |
| **Swipe To Close** toggle | On | Swipe to close the mobile menu, or to go back from a submenu. |
| **Reset Nav At Breakpoint** toggle | On | Closes open menus when the screen size crosses the mobile breakpoint. |

### Back Button

| Setting | Default | What it does |
| --- | --- | --- |
| **Hide Back Text** toggle | Off | The back button in mobile submenus shows only its arrow. |
| **Back Text** buttons | Back to parent | Back to parent: "Back to Services". Dropdown title: "Services". Options: Back to parent, Dropdown title. Shows when **Hide Back Text** is off. |
| **Back To Home Menu Text** text field | `Main Menu` | The back button text in first-level submenus. Shows when **Hide Back Text** is off. |
| **Swipe Tooltip Text** text field | `Swipe > back to` | The tip shown in a submenu. The parent name is added after it. |

### Offcanvas

| Setting | Default | What it does |
| --- | --- | --- |
| **Offcanvas Mode** toggle | Off | Uses the mobile menu (a side panel opened by the DWC Mobile Toggle) on every screen size. |
| **Flyout Offcanvas** toggle | Off | Submenus open as panels beside the side panel, not inside it. Shows when **Offcanvas Mode** is on. |
| **Flyout On Hover** toggle | Off | On desktop, flyout submenus open on hover instead of click. Shows when **Offcanvas Mode** is on. |

### CTA Buttons

| Setting | Default | What it does |
| --- | --- | --- |
| **Last Item Is Button** dropdown | None | Turns the last 1, 2 or 3 DWC Menu Items into buttons. Style them in Design > CTA Buttons. Options: None, Last Button, Last 2 Buttons, Last 3 Buttons. |
| **Non-Button Items Alignment** buttons | With Buttons | Where the other menu items sit when the buttons are at the end. Options: With Buttons, Left, Center. Shows when **Last Item Is Button** is not **None**. |

### Dropdown Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Parent-Relative Nested Dropdown** toggle | Off | Nested dropdowns open next to their parent item instead of lining up with the whole menu. Off while Stripe Style or Adaptive Height is on. |
| **Dropdown Vertical Alignment** dropdown | Menu Row | Where dropdowns open. Menu Row: below the DWC Menu Row. Last Visible Row: below the lowest header row on screen, following rows that hide on scroll. Custom Element: below the element you name. Options: Menu Row, Last Visible Row, Custom Element. |
| **Selector** text field | Empty | The element dropdowns open below. Example: `#my-row or .my-class`. Shows when **Dropdown Vertical Alignment** is **Custom Element**. |

### Dropdown Animation

| Setting | Default | What it does |
| --- | --- | --- |
| **Stripe Style** toggle | Off | Moving between mega menus, one panel slides and resizes to the next instead of closing and opening. Live site only: off in the builder. Shows when **Adaptive Height** is off. |
| **Adaptive Height** toggle | Off | Moving between mega menus, the panel background grows or shrinks to the next one's height. Live site only: off in the builder. Shows when **Stripe Style** is off. |
| **Animate Adaptive Content** toggle | Off | The content fades as the height changes. Shows when **Adaptive Height** is on. |

### Close Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Close Nav On Link Click** toggle | On | Clicking a link in the menu closes it. Useful for links to sections on the same page. |
| **Only Hash Links Close** toggle | Off | Only links to a section on the same page (#about) close the menu. |
| **Close On Mobile Only** toggle | Off | Link clicks close the menu only in the mobile menu. Desktop dropdowns stay open. |
| **Never Close For** text field | `.js-wpml-ls-item-toggle` | Links matching this CSS selector keep the menu open. Example: `.my-class, #my-id`. |

### Centered Logo

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | On desktop, puts the DWC Logo in the middle of the menu items. |
| **Center Guide** toggle | On | Shows a centre line to logged-in admins, to check the alignment. Shows when **Centered Logo > Enable** is on. |
| **Force Perfect Centering** toggle | On | Adds space so the logo sits in the exact centre, even when the items on each side differ in width. Shows when **Centered Logo > Enable** is on. |
| **Nudge (px)** number field | `0` | Moves the logo left (negative) or right (positive). Shows when **Centered Logo > Enable** is on. |
| **Allow Odd Item Count** toggle | On | Centres the logo even when the menu has an odd number of items. Shows when **Centered Logo > Enable** is on. |
| **Logo Position With Odd Count** buttons | After | With an odd count, the logo goes before or after the middle item. Options: Before, After. Shows when **Centered Logo > Enable** is on. |

### Advanced

| Setting | Default | What it does |
| --- | --- | --- |
| **Menu Auto Expansion** toggle | On | The mobile menu opens with the submenu of the current page already open. |
| **Tooltips** toggle | On | Shows the swipe tip in mobile submenus. |
| **Re-init On URL Change** toggle | Off | For sites that change pages without a full reload (page transition plugins). |
| **Breakin Into Nav List** toggle | Off | Elements moved into the mobile menu with the data-breakin attribute go into the menu list, not below it. |
| **Dropdown Edge Gutter (px)** number field | `25` | The smallest space between a dropdown and the edge of the screen. |

## Design tab

### Colors

| Setting | Default | What it does |
| --- | --- | --- |
| **Primary Color** color picker | `var(--primary, crimson)` | The accent color: hover color, active underline, CTA hover and more. |

### Menu Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | `var(--primary-clr)` (Colors > Primary Color) |  |
| **Active Color** color picker | `var(--menu-item-hover-clr)` (Menu Items > Hover Color) | The item of the page being viewed. |
| **Background** color picker | `initial` |  |
| **Hover Background** color picker | `hsl(from var(--primary-clr, crimson) h s l / 0.05)` |  |
| **Active Background** color picker | `initial` | The background of the current page's menu item. |
| **Font Size** size field | `0.75rem` |  |
| **Font Weight** text field | `500` | Takes 400 to 900. |
| **Inline Padding** size field | `clamp(0.75rem, 0.61rem + 0.56vw, 1.1rem)` |  |
| **Block Padding** size field | `1rem` |  |
| **Border Width** size field | `none` |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `#ddd` |  |
| **Radius** size field | `50vw` |  |
| **Gap Between Items** size field | `0rem` | Space between the top-level menu items. |
| **Active Underline Color** color picker | `var(--primary-clr)` (Colors > Primary Color) | The color of the current page's underline. Set Active Underline Height above 0 to show it. |
| **Active Underline Height** size field | `0px` | An underline under the current page's item. Above 0 shows it. |
| **Hover Effect** buttons | None | None: only the colours change. Text Roll: the text rolls up on hover (desktop). Options: None, Text Roll. |
| **Text Roll Padding** size field | `1rem` | Shows when **Hover Effect** is **Text Roll**. |

### Arrows

| Setting | Default | What it does |
| --- | --- | --- |
| **Arrow Visibility** dropdown | Show | The arrows next to dropdown items. Options: Show, Hide, Hide on Mobile, Hide on Desktop. |
| **Size** size field | `1.2em` |  |
| **Color** color picker | `var(--menu-item-clr)` (Menu Items > Color) |  |
| **Hover Color** color picker | `var(--menu-item-hover-clr)` (Menu Items > Hover Color) |  |
| **Gap** size field | `0.625rem` | Space between the text and its arrow. |

### Dropdowns

> These settings apply to every dropdown panel: nested dropdowns and mega menus.

| Setting | Default | What it does |
| --- | --- | --- |
| **Offset Gap** size field | `0px` | Space between the header and the dropdowns. |
| **Caret** toggle | Off | A small pointer above the open dropdown. It is as tall as the Offset Gap plus the border size, so set an Offset Gap to see it. |
| **Background** color picker | `var(--white, #fff)` |  |
| **Shadow** shadow | `0px 5px 50px -10px rgb(0 0 0 / 20%)` |  |
| **Radius** size field | `0rem` |  |
| **Border Size** size field | `1px` |  |
| **Border Color** color picker | `transparent` |  |
| **Hover Buffer Height** size field | `inherit` | An invisible area under the menu items that keeps a dropdown open while the mouse moves down to it. |
| **Preview Buffer Zone** toggle | Off | Shows the buffer areas. Builder only: no effect on the live site. |

### Nested Dropdowns

| Setting | Default | What it does |
| --- | --- | --- |
| **Nested Dropdown Width** size field | `200px` | Width of the dropdown lists. Each DWC Dropdown can override it (Design > Panel). |
| **Nested Offset Gap** size field | `0px` | Space between a dropdown and the nested dropdown that opens beside it. |
| **Inline Padding** size field | `min(calc(var(--dropdown-item-radius) / 3), 0.5em)` | Space inside the panel, left and right. |
| **Block Padding** size field | `var(--dropdown-content-inline-padding)` (Nested Dropdowns > Inline Padding) | Space inside the panel, top and bottom. |
| **Blend Open Dropdowns** toggle | On | Where open dropdowns touch, their corners are square, so they read as one panel. |
| **Active Overlay** toggle | On | Dims the parent dropdown while a nested dropdown is open. |
| **Active Overlay Color** color picker | `rgb(30 50 100 / 10%)` | Shows when **Active Overlay** is on. |
| **Inactive Blur** size field | `0px` | Blurs the parent dropdown while a nested dropdown is open. Shows when **Active Overlay** is on. |
| **Nested Buffer Width** size field | `50px` | An invisible area beside nested dropdowns that keeps them open while the mouse moves across. |

### Nested Dropdown Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | `var(--menu-item-hover-clr)` (Menu Items > Hover Color) |  |
| **Background** color picker | `initial` |  |
| **Hover Background** color picker | `hsl(from var(--primary-clr) h s l / 5%)` |  |
| **Font Size** size field | `var(--menu-item-font-size)` (Menu Items > Font Size) |  |
| **Inline Padding** size field | `var(--menu-item-inline-padding)` (Menu Items > Inline Padding) |  |
| **Block Padding** size field | `var(--menu-item-block-padding)` (Menu Items > Block Padding) |  |
| **Radius** size field | `var(--dropdown-content-border-radius)` (Dropdowns > Radius) |  |
| **Indent** size field | `0.6rem` | How far nested items are indented in the mobile menu (Submenu Reveal: Expand). |
| **Indent Line** text field | `solid 1px rgb(40 60 150 / 20%)` | The line on the left of an open submenu when Submenu Reveal is Accordion. Written as a border: style, width, color. |
| **Indent Background** color picker | `rgb(40 60 150 / 5%)` | The background of an open submenu when Submenu Reveal is Accordion. |

### Mega Menus

| Setting | Default | What it does |
| --- | --- | --- |
| **Mega Menu Width** text field | Empty | Width of every mega menu: a size in px, or the selector of an element to match its width. For full width, enter #dwc-header. Each DWC Mega Menu can override it (Content > Panel). Example: `1200px, #dwc-header or .class`. |
| **Inner Width** size field | `100%` | Maximum width of the content inside a mega menu, for example 1200px inside a full-width panel. |

### Backdrop

| Setting | Default | What it does |
| --- | --- | --- |
| **Hide Nav Backdrop** toggle | Off | Removes the shaded layer behind open dropdowns and the mobile menu. |
| **Backdrop Inside Header** toggle | Off | Puts the backdrop inside the header instead of over the whole page. Shows when **Hide Nav Backdrop** is off. |
| **Blur** size field | `0px` | Shows when **Hide Nav Backdrop** is off. |
| **Color** color picker | `rgba(0 0 0 / 30%)` | Shows when **Hide Nav Backdrop** is off. |

### Dropdown Animation

Shows when **Stripe Style** is on or **Adaptive Height** is on.

> Used by Stripe Style and Adaptive Height (Content > Dropdown Animation).

| Setting | Default | What it does |
| --- | --- | --- |
| **Background** color picker | `var(--dropdown-content-bg)` (Dropdowns > Background) |  |
| **Border Width** size field | `var(--dropdown-content-border-size)` (Dropdowns > Border Size) |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | Same as Dropdowns > Border Color |  |
| **Shadow** shadow | `0 0 30px rgb(39 50 59 / 10%)` |  |
| **Stripe Radius** size field | `1rem` | Shows when **Stripe Style** is on. |

### CTA Buttons

Shows when **Last Item Is Button** is not **None**.

> Turn the buttons on in Content > CTA Buttons.

#### CTA Button (last)

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | `var(--primary-clr)` (Colors > Primary Color) |  |
| **Inline Padding** size field | `var(--cta-inline-padding)` |  |
| **Block Padding** size field | `var(--cta-block-padding)` |  |
| **Border Width** size field | `none` |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `#000` |  |
| **Radius** size field | `50vw` |  |

#### CTA Button 2

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | `var(--primary-clr)` (Colors > Primary Color) |  |
| **Inline Padding** size field | `var(--cta-inline-padding)` |  |
| **Block Padding** size field | `var(--cta-block-padding)` |  |
| **Border Width** size field | `var(--menu-cta-border)` (CTA Button (last) > Border Width) |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `#000` |  |
| **Radius** size field | `var(--menu-cta-radius)` (CTA Button (last) > Radius) |  |

#### CTA Button 3

| Setting | Default | What it does |
| --- | --- | --- |
| **Text Color** color picker | `var(--white, #fff)` |  |
| **Background** color picker | `var(--black, #000)` |  |
| **Hover Text Color** color picker | `var(--white, #fff)` |  |
| **Hover Background** color picker | `var(--primary-clr)` (Colors > Primary Color) |  |
| **Inline Padding** size field | `var(--cta-inline-padding)` |  |
| **Block Padding** size field | `var(--cta-block-padding)` |  |
| **Border Width** size field | `var(--menu-cta-border)` (CTA Button (last) > Border Width) |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `#000` |  |
| **Radius** size field | `var(--menu-cta-radius)` (CTA Button (last) > Radius) |  |

### Mobile Menu

| Setting | Default | What it does |
| --- | --- | --- |
| **Width** size field | `min(450px, 100%)` |  |
| **Background** color picker | `var(--header-bg)` (DWC Header > Header > Background) |  |
| **Radius** size field | `var(--overlay-header-radius)` (DWC Header > Overlay > Radius) |  |
| **Top Bar Background** color picker | `var(--header-bg)` (DWC Header > Header > Background) | Used when Fullscreen is on or Transparent Mobile Top is off. |
| **Speed** number field | `1.2` | Opening and closing speed of the mobile menu. |
| **Easing** text field | `cubic-bezier(0.3, 0.68, 0.1, 1)` | Example: `cubic-bezier(0.3, 0.68, 0.1, 1)`. |
| **Submenu Slide-out Distance** size field | `100%` | How far to the side a closed submenu waits. It slides in from there when it opens, and back when it closes. Below 100%, set Submenu Slide-out Opacity to 0 so it stays hidden. |
| **Submenu Slide-out Opacity** number field | `1` | Opacity of a submenu at that position. It fades from this as it slides in, and back to it as it closes. |
| **Mobile Logo Size** size field | `60px` |  |

### Mobile Menu Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | `var(--primary-clr)` (Colors > Primary Color) |  |
| **Background** color picker | `initial` |  |
| **Font Size** size field | `1.125rem` |  |
| **Font Weight** text field | `500` | Takes 400 to 900. |
| **Border Width** size field | `1px` |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `rgba(0, 0, 0, 0.1)` |  |
| **Remove Menu Item Borders** toggle | Off | Removes the lines between the mobile menu items. |
| **Inline Padding** size field | `clamp(0.75rem, 0.61rem + 0.56vw, 1.1rem)` |  |
| **Block Padding** size field | `1rem` |  |
| **Expanded Parent Color** color picker | `var(--white, #fff)` | The text of an open parent item when Submenu Reveal is Accordion. |
| **Expanded Parent Background** color picker | `var(--black, #000)` | The background of an open parent item when Submenu Reveal is Accordion. |

### Mobile CTA

| Setting | Default | What it does |
| --- | --- | --- |
| **Max Width** size field | `100%` | The widest a CTA button gets in the mobile menu. |
| **Gap Offset** size field | `0` | Space between 2 or 3 CTA buttons in the mobile menu. |
| **Breakout Gap** size field | `1.25rem` | Space between a CTA moved into the header (Relocation: Move to header) and the mobile toggle. |

### Breakout Items

> Menu items moved into the header on mobile: DWC Menu Item > Relocation: Move to header, and DWC Mega Menu > Breakout. CTA buttons keep their own style.

| Setting | Default | What it does |
| --- | --- | --- |
| **Border Width** size field | `1px` |  |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. |
| **Border Color** color picker | `color-mix(in oklch, var(--primary-clr) 50%, transparent)` |  |
| **Inline Padding** size field | `0.5em` |  |
| **Block Padding** size field | `0.25em` | Icon items (Appearance: Icon) use Mobile Menu Items > Block Padding instead. |

### Back Button

| Setting | Default | What it does |
| --- | --- | --- |
| **Color** color picker | `var(--black, #000)` |  |
| **Font Size** size field | `1rem` |  |
| **Font Weight** text field | `500` | Takes 400 to 900. |
| **Text Transform** dropdown | Empty | Options: Uppercase, None, Capitalize, Lowercase. |
| **Background** color picker | `var(--mobile-menu-bg)` (Mobile Menu > Background) |  |
| **Icon Size** size field | `20px` |  |
<!-- settings:end -->
