# DWC Mobile Toggle

The menu button that opens the mobile menu, and the menu in Offcanvas Mode. It usually sits in the **DWC Menu Row**. It only shows on mobile, unless you turn on **Always Visible**.

See [Mobile Menu](../mobile-menu.md#the-menu-button).

<!-- settings:start -->
## Content tab

### Icon

| Setting | Default | What it does |
| --- | --- | --- |
| **Hamburger Icon** dropdown | Classic | The icon and how it animates into a close icon. Options: Classic, Two-line squeeze, Two-line spin, Two-line collapse, Three-line spin, Three-line collapse, Three-line arrow. |
| **Toggle Style** buttons | Classic | Techno: the lines have different lengths. Options: Classic, Techno. Shows when **Hamburger Icon** is **Classic**. |
| **Equalize Toggle Lines** toggle | Off | All three lines of the icon have the same length. Off: each line is shorter than the one above it. Shows when **Hamburger Icon** is **Classic** and **Toggle Style** is not **Techno**. |
| **Flip** toggle | Off | Mirrors the icon and puts the label on the other side. |

### Label

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable** toggle | Off | Text next to the icon. |
| **Label Mode** buttons | Open/Close | Open/Close: different text when the menu is open. Menu: the same text. Options: Open/Close, Menu. Shows when **Label > Enable** is on. |
| **Open Text** text field | `Menu` | Shown while the menu is closed. Shows when **Label > Enable** is on. |
| **Close Text** text field | `Close` | Shown while the menu is open. Shows when **Label > Enable** is on and **Label Mode** is not **Menu**. |
| **Fit Label To Text** toggle | On | The label resizes to fit the open or close text, with an animation, as the menu opens and closes. Off: the label keeps the width of the open text. Shows when **Label > Enable** is on and **Label Mode** is not **Menu**. |

### Behaviour

| Setting | Default | What it does |
| --- | --- | --- |
| **Target Nav** text field | Empty | The menu this toggle opens, when the page has more than one. Empty = the DWC Nav on the page. Example: `#my-nav or .my-nav`. |
| **Aria Label** text field | `Open Menu` | What screen readers announce for the toggle. |
| **Always Visible** toggle | Off | Shows the toggle on desktop too, and keeps it above a fullscreen mobile menu. |

## Design tab

### Icon

| Setting | Default | What it does |
| --- | --- | --- |
| **Size** size field | `2.1875rem` |  |
| **Color** color picker | `var(--black, #000)` |  |
| **Hover Color** color picker | `var(--primary, crimson)` |  |

### Pill

| Setting | Default | What it does |
| --- | --- | --- |
| **Pill Shape** toggle | Off | Puts the icon on a pill or circle background. |
| **Border Width** size field | `1px` | Shows when **Pill Shape** is on. |
| **Border Style** dropdown | Solid | Empty: solid. Options: Solid, Dashed, Dotted, Double, None. Shows when **Pill Shape** is on. |
| **Border Color** color picker | `rgb(0 0 0 / 21%)` | Shows when **Pill Shape** is on. |
| **Background** color picker | `rgb(236 236 236)` | Shows when **Pill Shape** is on. |
| **Inline Padding** size field | `0.75rem` | Left and right. Shows when **Pill Shape** is on. |
| **Block Padding** size field | `0.6rem` | Top and bottom. Shows when **Pill Shape** is on. |
| **Radius** size field | `50vw` | Shows when **Pill Shape** is on. |
| **Aspect Ratio** text field | `initial` | Shows when **Pill Shape** is on. |
| **Icon Size** size field | `16px` | Size of the icon inside the pill. Shows when **Pill Shape** is on. |

### Label

Shows when **Label > Enable** is on.

| Setting | Default | What it does |
| --- | --- | --- |
| **Font Size** size field | `1rem` |  |
| **Color** color picker | `#000` |  |
| **Gap** size field | `0.5rem` | Space between the icon and the label. |
<!-- settings:end -->
