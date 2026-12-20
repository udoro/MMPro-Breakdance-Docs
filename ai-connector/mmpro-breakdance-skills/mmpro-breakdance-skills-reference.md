# Mega Menu Pro for Breakdance: property reference

Generated from the plugin. Every path is relative to the element's `properties` in `edit-post` (insert or update).
Dropdown and button values are the quoted strings, not the labels. Leave a property out to keep its default.

## DWC Header

Element type: `DWCMegaMenuPro\DWCHeader`

Goes: Top level of a header template (parent id 1).

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.sticky.sticky_header` | boolean | `false` | Sticky Header. The header stays at the top of the screen while the page scrolls. |
| `content.sticky.scroll_down` | `"Default"` Keep All Rows, `"hide-row-1"` Hide Row 1, `"hide-row-2"` Hide Row 2, `"hide-row-3"` Hide Row 3, `"show-row-1"` Show only Row 1, `"show-row-2"` Show only Row 2, `"show-row-3"` Show only Row 3, `"hide-all-rows"` Hide All Rows | `"Default"` | Scroll Down Visibility. Which header rows hide while scrolling down. Rows are the DWC Header Rows, top to bottom. Only when content.sticky.sticky_header is set. |
| `content.sticky.scroll_up` | `"Default"` Stay Hidden, `"reverse"` Show All Rows, `"show-row-1"` Show Row 1, `"show-row-2"` Show Row 2, `"show-row-3"` Show Row 3 | `"Default"` | Scroll Up Visibility. What hidden rows do while scrolling up. Stay Hidden: they come back only at the top of the page. Show All Rows: they come back as soon as you scroll up, anywhere on the page. Only when content.sticky.sticky_header is set. |
| `content.sticky.scroll_distance` | string | `"200px"` | Scroll Visibility Distance. How far the page scrolls before rows hide or show. Only when content.sticky.sticky_header is set. |
| `content.overlay.overlay_header` | boolean | `false` | Overlay Header. The header floats over the first section, for example for a transparent header over a hero. |
| `content.overlay.overlay_mobile` | boolean | `false` | Overlay Header Mobile. The same on mobile. |
| `content.overlay.see_through_mobile` | boolean | `true` | See-Through on Mobile. The header rows keep their overlay background, blur or Liquid Glass on mobile. When off, every row turns solid (Header Background) when the menu slides in from the top. Default: On. Only when content.overlay.overlay_mobile is set. |
| `content.overlay.offset_section_padding` | boolean | `false` | Offset Section Padding. Adds top padding to the first section so the floating header does not cover its content. To skip a section, add the attribute data-no-padding to it. |
| `content.liquid_glass.enable` | boolean | `false` | Enable. A glass look that bends and refracts the page behind the header. Replaces the header Blur. |
| `content.liquid_glass.distortion` | number | `50` | Distortion. Higher = stronger bending, like thicker glass. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.surface_depth` | number | `5` | Surface Depth. Rainbow edges. Higher = more color separation. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.shininess` | number | `7` | Shininess. Lower = sharper reflections. Higher = softer, frosted. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.saturate` | number | `1.4` | Saturate. 0 = grey, 1 = unchanged, above 1 = more vivid. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.border_width` | `{number, unit, style}` | Saved: `1px` | Border Width. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | `"solid"` | Border Style. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.border_color` | string (color) | CSS: rgba(255, 255, 255, 0.3) | Border Color. Only when content.liquid_glass.enable is set. |
| `content.liquid_glass.shadow` | `{shadows: [...], style}` | Saved: `inset 0px 0px 2px 1px #ffffff14, inset 0px 0px 10px 4px #ffffff1a, 0px 6px 24px 0px #11111a0f, 0px 12px 40px 0px #11111a0d` | Shadow. Default: a soft inner glow and a soft drop shadow. Replaces the Overlay Shadow. Remove it for no shadow. Only when content.liquid_glass.enable is set. |
| `content.accessibility.skip_link` | boolean | `true` | Skip Link. A hidden "Skip to content" link that keyboard users reach first. |
| `content.accessibility.skip_links` | array of `{target, label}` |  | Skip Links. Where each skip link jumps to. Empty list = the main content is found automatically. Only when content.accessibility.skip_link is set. |
| `content.builder.demo_content` | boolean | `false` | Demo Content. Shows a demo page behind the header, tall enough to scroll, to preview Sticky, Overlay, Blur and Liquid Glass. Builder only: no effect on the live site. |
| `content.builder.dark_background` | boolean | `false` | Dark Mode. Turns the demo page dark, or the canvas when Demo Content is off, so white menu items and logos are easy to see. Builder only: no effect on the live site. |
| `design.header.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `design.header.blur` | `{number, unit, style}` | CSS: 10px | Blur. Blurs the page behind the header (frosted glass). |
| `design.header.inline_padding` | `{number, unit, style}` | CSS: 1rem | Inline Padding. Per breakpoint: an object keyed by breakpoint id. |
| `design.header.block_padding` | `{number, unit, style}` | CSS: 0.5rem | Block Padding. Per breakpoint: an object keyed by breakpoint id. |
| `design.header.min_height` | `{number, unit, style}` | CSS: 0px | Min Height. Per breakpoint: an object keyed by breakpoint id. |
| `design.sticky.bg` | string (color) | CSS: var(--header-bg) (Header > Background) | Sticky Background. Header background once the page has scrolled. |
| `design.sticky.scroll_margin` | `{number, unit, style}` | CSS: var(--dwc-header-div-height) | Scroll Margin. Space kept above a section when an anchor link (#about) scrolls to it, so the sticky header does not cover it. |
| `design.sticky.special_styles` | boolean | `false` | Special Sticky/Overlay Styles. Lets the header, menu items, logo and toggle use different colors before and after scrolling. Set them in Sticky/Overlay States. Needs Sticky Header. |
| `design.states.before.bg` | string (color) |  | Header Background. Every header row. Only when design.sticky.special_styles is set. |
| `design.states.before.text` | string (color) |  | Text Color. Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. Only when design.sticky.special_styles is set. |
| `design.states.before.item` | string (color) |  | Menu Item Color. Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before.item_hover` | string (color) |  | Menu Item Hover Color. Only when design.sticky.special_styles is set. |
| `design.states.before.svg` | string (color) |  | SVG Color. SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before.logo` | string (color) |  | Logo Color. Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before.toggle` | string (color) |  | Toggle Color. The mobile menu toggle and its label. Only when design.sticky.special_styles is set. |
| `design.states.before_open.bg` | string (color) |  | Header Background. Every header row. Only when design.sticky.special_styles is set. |
| `design.states.before_open.text` | string (color) |  | Text Color. Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. Only when design.sticky.special_styles is set. |
| `design.states.before_open.item` | string (color) |  | Menu Item Color. Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before_open.item_hover` | string (color) |  | Menu Item Hover Color. Only when design.sticky.special_styles is set. |
| `design.states.before_open.svg` | string (color) |  | SVG Color. SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before_open.logo` | string (color) |  | Logo Color. Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.before_open.toggle` | string (color) |  | Toggle Color. The mobile menu toggle and its label. Only when design.sticky.special_styles is set. |
| `design.states.after.bg` | string (color) |  | Header Background. Every header row. Only when design.sticky.special_styles is set. |
| `design.states.after.text` | string (color) |  | Text Color. Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. Only when design.sticky.special_styles is set. |
| `design.states.after.item` | string (color) |  | Menu Item Color. Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after.item_hover` | string (color) |  | Menu Item Hover Color. Only when design.sticky.special_styles is set. |
| `design.states.after.svg` | string (color) |  | SVG Color. SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after.logo` | string (color) |  | Logo Color. Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after.toggle` | string (color) |  | Toggle Color. The mobile menu toggle and its label. Only when design.sticky.special_styles is set. |
| `design.states.after_open.bg` | string (color) |  | Header Background. Every header row. Only when design.sticky.special_styles is set. |
| `design.states.after_open.text` | string (color) |  | Text Color. Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. Only when design.sticky.special_styles is set. |
| `design.states.after_open.item` | string (color) |  | Menu Item Color. Top-level menu items. Items inside dropdowns and CTA buttons keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after_open.item_hover` | string (color) |  | Menu Item Hover Color. Only when design.sticky.special_styles is set. |
| `design.states.after_open.svg` | string (color) |  | SVG Color. SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after_open.logo` | string (color) |  | Logo Color. Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.after_open.toggle` | string (color) |  | Toggle Color. The mobile menu toggle and its label. Only when design.sticky.special_styles is set. |
| `design.states.mobile_open.bg` | string (color) |  | Header Background. Every header row. Only when design.sticky.special_styles is set. |
| `design.states.mobile_open.text` | string (color) |  | Text Color. Text in the header rows, for example a utility bar. Menu items, logo and toggle have their own colors. Only when design.sticky.special_styles is set. |
| `design.states.mobile_open.svg` | string (color) |  | SVG Color. SVG icons in the header rows, top-level menu items and Icon menu items, and SVG logos. Icons inside dropdown panels keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.mobile_open.logo` | string (color) |  | Logo Color. Text and SVG logos. Overrides SVG Color for the logo. Image logos keep their colors. Only when design.sticky.special_styles is set. |
| `design.states.mobile_open.toggle` | string (color) |  | Toggle Color. The mobile menu toggle and its label. Only when design.sticky.special_styles is set. |
| `design.overlay.all_rows` | boolean | `false` | All Rows. Every header row gets the overlay look (width, radius, background, shadow, blur or Liquid Glass), not only the menu row. Remove Top Radius then applies to the first row. |
| `design.overlay.row_gap` | `{number, unit, style}` | CSS: 0px | Space Between Rows. Space between the header rows. |
| `design.overlay.merge_rows` | boolean | `false` | Merge Rows. The rows become one card: rounded outer corners, one shadow and one piece of Liquid Glass. Needs All Rows and no Space Between Rows. Only when design.overlay.all_rows is set and design.overlay.row_gap is not set, or design.overlay.all_rows is set and design.overlay.row_gap.number equals "0". |
| `design.overlay.width` | `{number, unit, style}` | CSS: 100% | Width |
| `design.overlay.bg` | string (color) | CSS: var(--header-bg) (Header > Background) | Background. Background before scrolling. Use a transparent color for a see-through header. |
| `design.overlay.active_bg` | string (color) | CSS: var(--header-bg) (Header > Background) | Active Background. Background while a dropdown is open or a menu item is hovered. |
| `design.overlay.radius` | `{number, unit, style}` | CSS: 0px | Radius |
| `design.overlay.remove_top_radius` | boolean | `false` | Remove Top Radius. Square top corners on the menu row, or with All Rows on the top row, for a header that touches the top of the screen. |
| `design.overlay.inset_inline` | `{number, unit, style}` | CSS: 0px | Inset Inline. Space between the header and the left and right screen edges. |
| `design.overlay.inset_block` | `{number, unit, style}` | CSS: 0px | Inset Block Start. Space between the header and the top of the screen. |
| `design.overlay.shadow` | `{shadows: [...], style}` | Saved: `0px 2px 20px 0px #00000033` | Shadow. Default: a soft drop shadow. Remove it for no shadow. With Liquid Glass on, the Liquid Glass Shadow replaces it. |
| `design.overlay.section_offset` | `{number, unit, style}` | CSS: clamp(10.3125rem, 11.1277rem + -2.7174vw, 8.75rem) | Section Offset Padding. Top padding added to the first section when Offset Section Padding is on. |
| `design.skip_link.bg` | string (color) | CSS: #111 | Background |
| `design.skip_link.hover_bg` | string (color) | CSS: #111 | Hover Background |
| `design.skip_link.color` | string (color) | CSS: var(--white, #fff) | Text Color |
| `design.skip_link.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color |
| `design.skip_link.font_size` | `{number, unit, style}` | CSS: 1rem | Font Size |
| `design.skip_link.font_weight` | string | CSS: 600 | Font Weight |
| `design.skip_link.padding_inline` | `{number, unit, style}` | CSS: 1.25rem | Inline Padding. Left and right. |
| `design.skip_link.padding_block` | `{number, unit, style}` |  | Block Padding. Top and bottom. |
| `design.skip_link.outline` | string | CSS: 3px solid var(--primary, #4da3ff) | Focus Outline |
| `design.skip_link.shadow` | `{shadows: [...], style}` | CSS: 0 4px 16px rgba(0, 0, 0, 0.25) | Shadow |

## DWC Menu Row

Element type: `DWCMegaMenuPro\DWCMenuRow`

Goes: direct child of DWCHeader.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `design.row.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `design.row.sticky_bg` | string (color) | CSS: var(--header-bg) (Row > Background) | Sticky Background. Row background once the page has scrolled (needs Sticky Header). |
| `design.row.container_width` | `{number, unit, style}` | CSS: 1366px | Container Width. Maximum width of the row content. Per breakpoint: an object keyed by breakpoint id. |
| `design.layout_v2` | Breakdance layout preset (see get-element-schemas) | | Container Layout |

## DWC Header Row

Element type: `DWCMegaMenuPro\DWCHeaderRow`

Goes: direct child of DWCHeader.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `design.row.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `design.row.sticky_bg` | string (color) | CSS: var(--header-bg) (Row > Background) | Sticky Background. Row background once the page has scrolled (needs Sticky Header). |
| `design.row.overlay_bg` | string (color) | CSS: var(--header-bg) (Row > Background) | Overlay Background. Row background before scrolling when Overlay Header is on. |
| `design.row.container_width` | `{number, unit, style}` | CSS: 1366px | Container Width. Maximum width of the row content. Per breakpoint: an object keyed by breakpoint id. |
| `design.row.inline_padding` | `{number, unit, style}` | CSS: var(--header-inline-padding) (DWC Header > Header > Inline Padding) | Inline Padding. Per breakpoint: an object keyed by breakpoint id. |
| `design.row.block_padding` | `{number, unit, style}` | CSS: 0px | Block Padding. Per breakpoint: an object keyed by breakpoint id. |
| `design.layout_v2` | Breakdance layout preset (see get-element-schemas) | | Container Layout |

## DWC Logo

Element type: `DWCMegaMenuPro\DWCLogo`

Goes: anywhere.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.logo.image` | `{id}` or `{id: -1, url}` |  | Image. The logo image. To use an SVG that can change color, paste it in Or SVG Code instead. |
| `content.logo.svg` | string |  | Or SVG Code. Paste an SVG to use it instead of the image. An inline SVG can change color before and after scrolling. |
| `content.logo.alt` | string |  | Alt Text |
| `content.logo.url` | string | `"/"` | Link |
| `content.logo.aria_label` | string | `"Home"` | Aria Label. What screen readers announce for the logo link. |
| `design.logo.height` | `{number, unit, style}` | CSS: 50px | Height. Per breakpoint: an object keyed by breakpoint id. |

## DWC Nav

Element type: `DWCMegaMenuPro\DWCNav`

Goes: inside DWCMenuRow (any depth).

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.wp_menu.enable` | boolean | `false` | Use WordPress Menu. Adds the items of a WordPress menu (Appearance > Menus) to this menu, next to the elements added here. |
| `content.wp_menu.menu` | WordPress menu slug string |  | Menu. A menu from Appearance > Menus. Sub-menus become dropdowns, at any depth. Only when content.wp_menu.enable is set. |
| `content.wp_menu.position` | `"before"` Before, `"after"` After | `"before"` | Position. Where the WordPress menu items go: before or after the elements added here. Only when content.wp_menu.enable is set and content.wp_menu.menu is set. |
| `content.mobile.preview_mobile` | boolean | `false` | Preview Mobile Menu. Shows the mobile menu open at mobile breakpoints in the builder. Builder only: no effect on the live site. |
| `content.mobile.breakpoint` | breakpoint id string | `"breakpoint_tablet_landscape"` | Mobile Menu From. At this breakpoint and below, the menu becomes the mobile menu. |
| `content.mobile.slide_in` | `"right"` Right, `"left"` Left, `"top"` Top, `"bottom"` Bottom, `"right top"` Right Top, `"right bottom"` Right Bottom, `"expand down"` Expand Down (from Header) | `"right"` | Slide In Direction |
| `content.mobile.submenu_reveal` | `"slide"` Slide, `"expand"` Accordion | `"slide"` | Submenu Reveal. Slide: a submenu slides in as a new panel. Accordion: it opens below its item. Tabbed Navs in mega menus follow this too. |
| `content.mobile.fade_items` | boolean | `false` | Fade Items On Slide. The items fade out as a submenu slides in. Only when content.mobile.submenu_reveal not equals "expand". |
| `content.mobile.fade_header_items` | boolean | `false` | Fade Header Items While Open. While the mobile menu is open, the logo and the items moved into the header (Relocation or Breakout) fade out. The toggle stays. |
| `content.mobile.fade_in_items` | boolean | `false` | Fade In Items. The menu items fade in one after another as the mobile menu opens. |
| `content.mobile.fullscreen` | boolean | `false` | Fullscreen Mobile Menu. The mobile menu covers the whole screen, above the header. |
| `content.mobile.transparent_top` | boolean | `true` | Transparent Mobile Top. The top bar of the mobile menu (close button) has no background. Only when content.mobile.fullscreen is not set. |
| `content.mobile.mobile_logo` | `{id}` or `{id: -1, url}` |  | Mobile Logo. Shown at the top of the fullscreen mobile menu. Empty = a copy of the DWC Logo. |
| `content.mobile.hide_mobile_logo` | boolean | `false` | Hide Mobile Logo In Fullscreen. Hides the logo at the top of the fullscreen mobile menu. |
| `content.mobile.swipe_to_close` | boolean | `true` | Swipe To Close. Swipe to close the mobile menu, or to go back from a submenu. |
| `content.mobile.reset_on_breakpoint` | boolean | `true` | Reset Nav At Breakpoint. Closes open menus when the screen size crosses the mobile breakpoint. |
| `content.back_button.hide_back_text` | boolean | `false` | Hide Back Text. The back button in mobile submenus shows only its arrow. |
| `content.back_button.back_text_mode` | `"back-to"` Back to parent, `"title"` Dropdown title | `"back-to"` | Back Text. Back to parent: "Back to Services". Dropdown title: "Services". Only when content.back_button.hide_back_text is not set. |
| `content.back_button.back_home_text` | string | `"Main Menu"` | Back To Home Menu Text. The back button text in first-level submenus. Only when content.back_button.hide_back_text is not set. |
| `content.back_button.swipe_text` | string | `"Swipe > back to"` | Swipe Tooltip Text. The tip shown in a submenu. The parent name is added after it. |
| `content.offcanvas.offcanvas` | boolean | `false` | Offcanvas Mode. Uses the mobile menu (a side panel opened by the DWC Mobile Toggle) on every screen size. |
| `content.offcanvas.flyout` | boolean | `false` | Flyout Offcanvas. Submenus open as panels beside the side panel, not inside it. Only when content.offcanvas.offcanvas is set. |
| `content.offcanvas.flyout_hover` | boolean | `false` | Flyout On Hover. On desktop, flyout submenus open on hover instead of click. Only when content.offcanvas.offcanvas is set. |
| `content.cta.last_item_button` | `"false"` None, `"true"` Last Button, `"true-2"` Last 2 Buttons, `"true-3"` Last 3 Buttons | `"false"` | Last Item Is Button. Turns the last 1, 2 or 3 DWC Menu Items into buttons. Style them in Design > CTA Buttons. |
| `content.cta.non_button_alignment` | `"Default"` With Buttons, `"left"` Left, `"center"` Center | `"Default"` | Non-Button Items Alignment. Where the other menu items sit when the buttons are at the end. Only when content.cta.last_item_button not equals "false". |
| `content.dropdown_behaviour.parent_relative` | boolean | `false` | Parent-Relative Nested Dropdown. Nested dropdowns open next to their parent item instead of lining up with the whole menu. Off while Stripe Style or Adaptive Height is on. |
| `content.dropdown_behaviour.vertical_mode` | `"menu-row"` Menu Row, `"last-visible-row"` Last Visible Row, `"custom"` Custom Element | `"menu-row"` | Dropdown Vertical Alignment. Where dropdowns open. Menu Row: below the DWC Menu Row. Last Visible Row: below the lowest header row on screen, following rows that hide on scroll. Custom Element: below the element you name. |
| `content.dropdown_behaviour.vertical_alignment` | string |  | Selector. The element dropdowns open below. Only when content.dropdown_behaviour.vertical_mode equals "custom" or content.dropdown_behaviour.vertical_mode is not set. |
| `content.animation.stripe` | boolean | `false` | Stripe Style. Moving between mega menus, one panel slides and resizes to the next instead of closing and opening. Live site only: off in the builder. Only when content.animation.adaptive_height is not set. |
| `content.animation.adaptive_height` | boolean | `false` | Adaptive Height. Moving between mega menus, the panel background grows or shrinks to the next one's height. Live site only: off in the builder. Only when content.animation.stripe is not set. |
| `content.animation.animate_content` | boolean | `false` | Animate Adaptive Content. The content fades as the height changes. Only when content.animation.adaptive_height is set. |
| `content.close.on_link_click` | boolean | `true` | Close Nav On Link Click. Clicking a link in the menu closes it. Useful for links to sections on the same page. |
| `content.close.hash_only` | boolean | `false` | Only Hash Links Close. Only links to a section on the same page (#about) close the menu. |
| `content.close.mobile_only` | boolean | `false` | Close On Mobile Only. Link clicks close the menu only in the mobile menu. Desktop dropdowns stay open. |
| `content.close.exclude` | string | `".js-wpml-ls-item-toggle"` | Never Close For. Links matching this CSS selector keep the menu open. |
| `content.centered_logo.enable` | boolean | `false` | Enable. On desktop, puts the DWC Logo in the middle of the menu items. |
| `content.centered_logo.guide` | boolean | `true` | Center Guide. Shows a centre line to logged-in admins, to check the alignment. Only when content.centered_logo.enable is set. |
| `content.centered_logo.force` | boolean | `true` | Force Perfect Centering. Adds space so the logo sits in the exact centre, even when the items on each side differ in width. Only when content.centered_logo.enable is set. |
| `content.centered_logo.nudge` | number | `0` | Nudge (px). Moves the logo left (negative) or right (positive). Only when content.centered_logo.enable is set. |
| `content.centered_logo.odd_items` | boolean | `true` | Allow Odd Item Count. Centres the logo even when the menu has an odd number of items. Only when content.centered_logo.enable is set. |
| `content.centered_logo.odd_position` | `"before"` Before, `"after"` After | `"after"` | Logo Position With Odd Count. With an odd count, the logo goes before or after the middle item. Only when content.centered_logo.enable is set. |
| `content.advanced.auto_expansion` | boolean | `true` | Menu Auto Expansion. The mobile menu opens with the submenu of the current page already open. |
| `content.advanced.tooltips` | boolean | `true` | Tooltips. Shows the swipe tip in mobile submenus. |
| `content.advanced.spa` | boolean | `false` | Re-init On URL Change. For sites that change pages without a full reload (page transition plugins). |
| `content.advanced.breakin_list` | boolean | `false` | Breakin Into Nav List. Elements moved into the mobile menu with the data-breakin attribute go into the menu list, not below it. |
| `content.advanced.gutter` | number | `25` | Dropdown Edge Gutter (px). The smallest space between a dropdown and the edge of the screen. |
| `design.colors.primary` | string (color) | CSS: var(--primary, crimson) | Primary Color. The accent color: hover color, active underline, CTA hover and more. |
| `design.items.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.items.hover_color` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Hover Color |
| `design.items.active_color` | string (color) | CSS: var(--menu-item-hover-clr) (Menu Items > Hover Color) | Active Color. The item of the page being viewed. |
| `design.items.bg` | string (color) | CSS: initial | Background |
| `design.items.hover_bg` | string (color) | CSS: hsl(from var(--primary-clr, crimson) h s l / 0.05) | Hover Background |
| `design.items.active_bg` | string (color) | CSS: initial | Active Background. The background of the current page's menu item. |
| `design.items.font_size` | `{number, unit, style}` | CSS: 0.75rem | Font Size |
| `design.items.font_weight` | string | CSS: 500 | Font Weight |
| `design.items.inline_padding` | `{number, unit, style}` | CSS: clamp(0.75rem, 0.61rem + 0.56vw, 1.1rem) | Inline Padding |
| `design.items.block_padding` | `{number, unit, style}` | CSS: 1rem | Block Padding |
| `design.items.border_width` | `{number, unit, style}` | CSS: none | Border Width |
| `design.items.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. |
| `design.items.border_color` | string (color) |  | Border Color |
| `design.items.radius` | `{number, unit, style}` | CSS: 50vw | Radius |
| `design.items.gap` | `{number, unit, style}` | CSS: 0rem | Gap Between Items. Space between the top-level menu items. |
| `design.items.active_border_color` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Active Underline Color. The color of the current page's underline. Set Active Underline Height above 0 to show it. |
| `design.items.active_border_height` | `{number, unit, style}` | CSS: 0px | Active Underline Height. An underline under the current page's item. Above 0 shows it. |
| `design.items.hover_effect` | `"Default"` None, `"roll"` Text Roll | `"Default"` | Hover Effect. None: only the colours change. Text Roll: the text rolls up on hover (desktop). |
| `design.items.roll_padding` | `{number, unit, style}` | CSS: 1rem | Text Roll Padding. Only when design.items.hover_effect equals "roll". |
| `design.arrows.arrow_visibility` | `"default"` Show, `"hide"` Hide, `"hide on mobile"` Hide on Mobile, `"hide on desktop"` Hide on Desktop | `"default"` | Arrow Visibility. The arrows next to dropdown items. |
| `design.arrows.size` | `{number, unit, style}` | CSS: 1.2em | Size |
| `design.arrows.color` | string (color) | CSS: var(--menu-item-clr) (Menu Items > Color) | Color |
| `design.arrows.hover_color` | string (color) | CSS: var(--menu-item-hover-clr) (Menu Items > Hover Color) | Hover Color |
| `design.arrows.gap` | `{number, unit, style}` | CSS: 0.625rem | Gap. Space between the text and its arrow. |
| `design.dropdowns.offset_gap` | `{number, unit, style}` | CSS: 0px | Offset Gap. Space between the header and the dropdowns. |
| `design.dropdowns.caret` | boolean | `false` | Caret. A small pointer above the open dropdown. It is as tall as the Offset Gap plus the border size, so set an Offset Gap to see it. |
| `design.dropdowns.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `design.dropdowns.shadow` | `{shadows: [...], style}` | CSS: 0px 5px 50px -10px rgb(0 0 0 / 20%) | Shadow |
| `design.dropdowns.radius` | `{number, unit, style}` | CSS: 0rem | Radius |
| `design.dropdowns.border_size` | `{number, unit, style}` | CSS: 1px | Border Size |
| `design.dropdowns.border_color` | string (color) | CSS: transparent | Border Color |
| `design.dropdowns.buffer_height` | `{number, unit, style}` | CSS: inherit | Hover Buffer Height. An invisible area under the menu items that keeps a dropdown open while the mouse moves down to it. |
| `design.dropdowns.preview_buffer` | boolean | `false` | Preview Buffer Zone. Shows the buffer areas. Builder only: no effect on the live site. |
| `design.nested.width` | `{number, unit, style}` | CSS: 200px | Nested Dropdown Width. Width of the dropdown lists. Each DWC Dropdown can override it (Design > Panel). |
| `design.nested.offset_gap` | `{number, unit, style}` | CSS: 0px | Nested Offset Gap. Space between a dropdown and the nested dropdown that opens beside it. |
| `design.nested.inline_padding` | `{number, unit, style}` | CSS: min(calc(var(--dropdown-item-radius) / 3), 0.5em) | Inline Padding. Space inside the panel, left and right. |
| `design.nested.block_padding` | `{number, unit, style}` | CSS: var(--dropdown-content-inline-padding) (Nested Dropdowns > Inline Padding) | Block Padding. Space inside the panel, top and bottom. |
| `design.nested.blend` | boolean | `true` | Blend Open Dropdowns. Where open dropdowns touch, their corners are square, so they read as one panel. |
| `design.nested.active_overlay` | boolean | `true` | Active Overlay. Dims the parent dropdown while a nested dropdown is open. |
| `design.nested.overlay_color` | string (color) | CSS: rgb(30 50 100 / 10%) | Active Overlay Color. Only when design.nested.active_overlay is set. |
| `design.nested.inactive_blur` | `{number, unit, style}` | CSS: 0px | Inactive Blur. Blurs the parent dropdown while a nested dropdown is open. Only when design.nested.active_overlay is set. |
| `design.nested.buffer_width` | `{number, unit, style}` | CSS: 50px | Nested Buffer Width. An invisible area beside nested dropdowns that keeps them open while the mouse moves across. |
| `design.dd_items.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.dd_items.hover_color` | string (color) | CSS: var(--menu-item-hover-clr) (Menu Items > Hover Color) | Hover Color |
| `design.dd_items.bg` | string (color) | CSS: initial | Background |
| `design.dd_items.hover_bg` | string (color) | CSS: hsl(from var(--primary-clr) h s l / 5%) | Hover Background |
| `design.dd_items.font_size` | `{number, unit, style}` | CSS: var(--menu-item-font-size) (Menu Items > Font Size) | Font Size |
| `design.dd_items.inline_padding` | `{number, unit, style}` | CSS: var(--menu-item-inline-padding) (Menu Items > Inline Padding) | Inline Padding |
| `design.dd_items.block_padding` | `{number, unit, style}` | CSS: var(--menu-item-block-padding) (Menu Items > Block Padding) | Block Padding |
| `design.dd_items.radius` | `{number, unit, style}` | CSS: var(--dropdown-content-border-radius) (Dropdowns > Radius) | Radius |
| `design.dd_items.indent` | `{number, unit, style}` | CSS: 0.6rem | Indent. How far nested items are indented in the mobile menu (Submenu Reveal: Expand). |
| `design.dd_items.indent_line` | string | CSS: solid 1px rgb(40 60 150 / 20%) | Indent Line. The line on the left of an open submenu when Submenu Reveal is Accordion. Written as a border: style, width, color. |
| `design.dd_items.indent_bg` | string (color) | CSS: rgb(40 60 150 / 5%) | Indent Background. The background of an open submenu when Submenu Reveal is Accordion. |
| `design.mega.width` | string |  | Mega Menu Width. Width of every mega menu: a size in px, or the selector of an element to match its width. For full width, enter #dwc-header. Each DWC Mega Menu can override it (Content > Panel). |
| `design.mega.inner_width` | `{number, unit, style}` | CSS: 100% | Inner Width. Maximum width of the content inside a mega menu, for example 1200px inside a full-width panel. |
| `design.backdrop.hide` | boolean | `false` | Hide Nav Backdrop. Removes the shaded layer behind open dropdowns and the mobile menu. |
| `design.backdrop.inside_header` | boolean | `false` | Backdrop Inside Header. Puts the backdrop inside the header instead of over the whole page. Only when design.backdrop.hide is not set. |
| `design.backdrop.blur` | `{number, unit, style}` | CSS: 0px | Blur. Only when design.backdrop.hide is not set. |
| `design.backdrop.color` | string (color) | CSS: rgba(0 0 0 / 30%) | Color. Only when design.backdrop.hide is not set. |
| `design.animation.bg` | string (color) | CSS: var(--dropdown-content-bg) (Dropdowns > Background) | Background. Only when content.animation.stripe is set or content.animation.adaptive_height is set. |
| `design.animation.border_width` | `{number, unit, style}` | CSS: var(--dropdown-content-border-size) (Dropdowns > Border Size) | Border Width. Only when content.animation.stripe is set or content.animation.adaptive_height is set. |
| `design.animation.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. Only when content.animation.stripe is set or content.animation.adaptive_height is set. |
| `design.animation.border_color` | string (color) |  | Border Color. Only when content.animation.stripe is set or content.animation.adaptive_height is set. |
| `design.animation.shadow` | `{shadows: [...], style}` | CSS: 0 0 30px rgb(39 50 59 / 10%) | Shadow. Only when content.animation.stripe is set or content.animation.adaptive_height is set. |
| `design.animation.stripe_radius` | `{number, unit, style}` | CSS: 1rem | Stripe Radius. Only when content.animation.stripe is set or content.animation.adaptive_height is set. Only when content.animation.stripe is set. |
| `design.cta.cta1.color` | string (color) | CSS: var(--white, #fff) | Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.bg` | string (color) | CSS: var(--black, #000) | Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.hover_bg` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Hover Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.inline_padding` | `{number, unit, style}` | CSS: var(--cta-inline-padding) | Inline Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.block_padding` | `{number, unit, style}` | CSS: var(--cta-block-padding) | Block Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.border_width` | `{number, unit, style}` | CSS: none | Border Width. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.border_color` | string (color) |  | Border Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta1.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.color` | string (color) | CSS: var(--white, #fff) | Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.bg` | string (color) | CSS: var(--black, #000) | Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.hover_bg` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Hover Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.inline_padding` | `{number, unit, style}` | CSS: var(--cta-inline-padding) | Inline Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.block_padding` | `{number, unit, style}` | CSS: var(--cta-block-padding) | Block Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.border_width` | `{number, unit, style}` | CSS: var(--menu-cta-border) (CTA Button (last) > Border Width) | Border Width. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.border_color` | string (color) |  | Border Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta2.radius` | `{number, unit, style}` | CSS: var(--menu-cta-radius) (CTA Button (last) > Radius) | Radius. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.color` | string (color) | CSS: var(--white, #fff) | Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.bg` | string (color) | CSS: var(--black, #000) | Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.hover_bg` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Hover Background. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.inline_padding` | `{number, unit, style}` | CSS: var(--cta-inline-padding) | Inline Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.block_padding` | `{number, unit, style}` | CSS: var(--cta-block-padding) | Block Padding. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.border_width` | `{number, unit, style}` | CSS: var(--menu-cta-border) (CTA Button (last) > Border Width) | Border Width. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.border_color` | string (color) |  | Border Color. Only when content.cta.last_item_button not equals "false". |
| `design.cta.cta3.radius` | `{number, unit, style}` | CSS: var(--menu-cta-radius) (CTA Button (last) > Radius) | Radius. Only when content.cta.last_item_button not equals "false". |
| `design.mobile_menu.width` | `{number, unit, style}` | CSS: min(450px, 100%) | Width |
| `design.mobile_menu.bg` | string (color) | CSS: var(--header-bg) (DWC Header > Header > Background) | Background |
| `design.mobile_menu.radius` | `{number, unit, style}` | CSS: var(--overlay-header-radius) (DWC Header > Overlay > Radius) | Radius |
| `design.mobile_menu.top_bg` | string (color) | CSS: var(--header-bg) (DWC Header > Header > Background) | Top Bar Background. Used when Fullscreen is on or Transparent Mobile Top is off. |
| `design.mobile_menu.speed` | number | CSS: 1.2 | Speed. Opening and closing speed of the mobile menu. |
| `design.mobile_menu.easing` | string | CSS: cubic-bezier(0.3, 0.68, 0.1, 1) | Easing |
| `design.mobile_menu.slide_distance` | `{number, unit, style}` | CSS: 100% | Submenu Slide-out Distance. How far to the side a closed submenu waits. It slides in from there when it opens, and back when it closes. Below 100%, set Submenu Slide-out Opacity to 0 so it stays hidden. |
| `design.mobile_menu.slide_opacity` | number | CSS: 1 | Submenu Slide-out Opacity. Opacity of a submenu at that position. It fades from this as it slides in, and back to it as it closes. |
| `design.mobile_menu.logo_size` | `{number, unit, style}` | CSS: 60px | Mobile Logo Size |
| `design.mobile_items.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.mobile_items.hover_color` | string (color) | CSS: var(--primary-clr) (Colors > Primary Color) | Hover Color |
| `design.mobile_items.bg` | string (color) | CSS: initial | Background |
| `design.mobile_items.font_size` | `{number, unit, style}` | CSS: 1.125rem | Font Size |
| `design.mobile_items.font_weight` | string | CSS: 500 | Font Weight |
| `design.mobile_items.border_width` | `{number, unit, style}` | CSS: 1px | Border Width |
| `design.mobile_items.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. |
| `design.mobile_items.border_color` | string (color) |  | Border Color |
| `design.mobile_items.remove_borders` | boolean | `false` | Remove Menu Item Borders. Removes the lines between the mobile menu items. |
| `design.mobile_items.inline_padding` | `{number, unit, style}` | CSS: clamp(0.75rem, 0.61rem + 0.56vw, 1.1rem) | Inline Padding |
| `design.mobile_items.block_padding` | `{number, unit, style}` | CSS: 1rem | Block Padding |
| `design.mobile_items.expanded_color` | string (color) | CSS: var(--white, #fff) | Expanded Parent Color. The text of an open parent item when Submenu Reveal is Accordion. |
| `design.mobile_items.expanded_bg` | string (color) | CSS: var(--black, #000) | Expanded Parent Background. The background of an open parent item when Submenu Reveal is Accordion. |
| `design.mobile_cta.width` | `{number, unit, style}` | CSS: 100% | Max Width. The widest a CTA button gets in the mobile menu. |
| `design.mobile_cta.gap_offset` | `{number, unit, style}` | CSS: 0 | Gap Offset. Space between 2 or 3 CTA buttons in the mobile menu. |
| `design.mobile_cta.breakout_gap` | `{number, unit, style}` | CSS: 1.25rem | Breakout Gap. Space between a CTA moved into the header (Relocation: Move to header) and the mobile toggle. |
| `design.breakout.border_width` | `{number, unit, style}` | CSS: 1px | Border Width |
| `design.breakout.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. |
| `design.breakout.border_color` | string (color) |  | Border Color |
| `design.breakout.inline_padding` | `{number, unit, style}` | CSS: 0.5em | Inline Padding |
| `design.breakout.block_padding` | `{number, unit, style}` | CSS: 0.25em | Block Padding. Icon items (Appearance: Icon) use Mobile Menu Items > Block Padding instead. |
| `design.back.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.back.font_size` | `{number, unit, style}` | CSS: 1rem | Font Size |
| `design.back.font_weight` | string | CSS: 500 | Font Weight |
| `design.back.transform` | `"uppercase"` Uppercase, `"none"` None, `"capitalize"` Capitalize, `"lowercase"` Lowercase |  | Text Transform |
| `design.back.bg` | string (color) | CSS: var(--mobile-menu-bg) (Mobile Menu > Background) | Background |
| `design.back.icon_size` | `{number, unit, style}` | CSS: 20px | Icon Size |

## DWC Menu Item

Element type: `DWCMegaMenuPro\DWCMenuItem`

Goes: direct child of DWCNav or DWCDropdown.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.link.text` | string | `"Link Item"` | Text. Only when content.link.custom is not set. |
| `content.link.link` | `{type: "url", url}` |  | Link. Only when content.link.custom is not set. |
| `content.link.custom` | boolean | `false` | Custom Link Content. Shows the child elements you add instead of Text and Link. Build the link inside it, for example a Container Link with an icon and text. |
| `content.link.link_class` | string |  | Link Class. Extra CSS class on the link. Only when content.link.custom is not set. |
| `content.link.visibility` | `"Default"` Always, `"hide-on-desktop"` Mobile only, `"hide-on-mobile"` Desktop only | `"Default"` | Visibility |
| `content.badge.text` | string |  | Text. A small label next to the item. Empty = no badge. |
| `content.relocation.mode` | `"none"` None, `"breakout"` Move to header on mobile, `"breakinto"` Move to a container on mobile, `"breakin"` Move to mobile menu footer | `"none"` | Mode. Moves this item out of the menu on mobile, for example a CTA that stays in the header next to the toggle. |
| `content.relocation.return_bp` | breakpoint id string |  | Return To Menu Below. Below this breakpoint the item goes back into the mobile menu. Empty = it stays in the header. Only when content.relocation.mode equals "breakout". |
| `content.relocation.target` | string |  | Target Container. The element the item moves into on mobile. Only when content.relocation.mode equals "breakinto". |
| `content.relocation.at_bp` | breakpoint id string |  | At Breakpoint. Empty = the DWC Nav mobile breakpoint. Only when content.relocation.mode equals "breakinto". |
| `design.item.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.item.hover_color` | string (color) | CSS: var(--primary-clr) (DWC Nav > Colors > Primary Color) | Hover Color |
| `design.item.bg` | string (color) | CSS: initial | Background |
| `design.item.hover_bg` | string (color) | CSS: hsl(from var(--primary-clr, crimson) h s l / 0.05) | Hover Background |
| `design.badge.font_size` | `{number, unit, style}` | CSS: 0.75rem | Font Size |
| `design.badge.color` | string (color) | CSS: #fff | Color |
| `design.badge.bg` | string (color) | CSS: #000 | Background |
| `design.badge.radius` | `{number, unit, style}` | CSS: 0.5em | Radius |
| `design.badge.padding_inline` | `{number, unit, style}` | CSS: 0.5em | Inline Padding. Left and right. |
| `design.badge.padding_block` | `{number, unit, style}` |  | Block Padding. Top and bottom. |
| `design.badge.gap` | `{number, unit, style}` | CSS: 1em | Gap. Space between the text and the badge. |

## DWC Dropdown

Element type: `DWCMegaMenuPro\DWCDropdown`

Goes: direct child of DWCNav or DWCDropdown.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.general.text` | string | `"Dropdown"` | Text. The menu item text. |
| `content.general.menu_id` | string |  | Menu ID. A fixed name for Open in Menu links (#menu=features). Empty = the Text. |
| `content.general.link_parent` | boolean | `false` | Link Parent Item. The text becomes a link to its own page. The arrow opens the dropdown. |
| `content.general.url` | `{type: "url", url}` |  | URL. Only when content.general.link_parent is set. |
| `content.general.trigger` | `"both"` Hover or Click, `"hover"` Hover, `"click"` Click | `"both"` | Open On |
| `content.general.visibility` | `"Default"` Always, `"hide-on-desktop"` Mobile only, `"hide-on-mobile"` Desktop only | `"Default"` | Visibility |
| `content.wp_menu.enable` | boolean | `false` | Use WordPress Menu. Adds the items of a WordPress menu (Appearance > Menus) to this dropdown, next to the elements added here. |
| `content.wp_menu.menu` | WordPress menu slug string |  | Menu. A menu from Appearance > Menus. Sub-menus become dropdowns, at any depth. Only when content.wp_menu.enable is set. |
| `content.wp_menu.position` | `"before"` Before, `"after"` After | `"before"` | Position. Where the WordPress menu items go: before or after the elements added here. Only when content.wp_menu.enable is set and content.wp_menu.menu is set. |
| `content.panel.width` | `{number, unit, style}` | CSS: 200px | Width |
| `content.panel.alignment` | `"left"` Left, `"center"` Center, `"right"` Right | `"left"` | Content Alignment. Lines the panel up with the left edge, centre or right edge of its menu item. |
| `content.panel.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `content.panel.inline_padding` | `{number, unit, style}` | CSS: min(calc(var(--dropdown-item-radius) / 3), 0.5em) | Inline Padding. Per breakpoint: an object keyed by breakpoint id. |
| `content.panel.block_padding` | `{number, unit, style}` | CSS: var(--dropdown-content-inline-padding) (Panel > Inline Padding) | Block Padding. Per breakpoint: an object keyed by breakpoint id. |
| `content.behaviour.equal_heights` | boolean | `false` | Equal Heights. All nested dropdowns inside this one get the same height. |
| `content.behaviour.exclude_equal` | boolean | `false` | Exclude From Equal Height. This dropdown keeps its own height when its parent uses Equal Heights. |
| `content.behaviour.parent_relative` | boolean | `false` | Parent Relative. This dropdown opens next to its item instead of lining up with the whole menu. |
| `content.mobile_behaviour.submenu_reveal` | `"default"` Default, `"expand"` Accordion, `"slide"` Slide | `"default"` | Submenu Reveal (mobile). Default: uses DWC Nav > Mobile Menu > Submenu Reveal. |
| `content.builder.keep_open` | boolean | `false` | Keep Open. Keeps this panel open in the builder while you style the DWC Nav or other elements. Selecting the panel or anything in it already opens it. Builder only: no effect on the live site. |
| `design.arrow.no_arrow` | boolean | `false` | No Arrow |
| `design.arrow.arrow_icon` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | Custom Arrow Icon. Replaces the down arrow. Only when design.arrow.no_arrow is not set. |
| `design.appearance.appearance` | `"default"` Text, `"button"` Button, `"icon"` Icon | `"default"` | Appearance. Button: a pill with the text. Icon: a round icon, for example a search or cart icon. Both sit at the end of the menu. |
| `design.appearance.button.bg` | string (color) | CSS: var(--black, #000) | Background. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.color` | string (color) | CSS: var(--white, #fff) | Text Color. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.hover_bg` | string (color) | CSS: var(--black, #000) | Hover Background. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.inline_padding` | `{number, unit, style}` | CSS: 1.5rem | Inline Padding. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.block_padding` | `{number, unit, style}` | CSS: 1rem | Block Padding. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.mobile_width` | `{number, unit, style}` | CSS: 200px | Width On Mobile. The button width in the mobile menu. Only when design.appearance.appearance equals "button". |
| `design.appearance.icon.icon` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | Icon. The icon in the round button, for example a search or bag icon. Empty = the Custom Arrow Icon (Design > Arrow), else a down arrow. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.bg` | string (color) | CSS: var(--black, #000) | Background. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.hover_bg` | string (color) | CSS: var(--black, #000) | Hover Background. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_color` | string (color) | CSS: var(--white, #fff) | Icon Color. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_hover_color` | string (color) | CSS: var(--white, #fff) | Icon Hover Color. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_size` | `{number, unit, style}` | CSS: 0.875rem | Icon Size. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.diameter` | `{number, unit, style}` | CSS: 2.8125rem | Button Diameter. The width and height of the round button. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when design.appearance.appearance equals "icon". |

## DWC Mega Menu

Element type: `DWCMegaMenuPro\DWCMegaMenu`

Goes: direct child of DWCNav.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.general.text` | string | `"Mega Menu"` | Text. The menu item text. |
| `content.general.menu_id` | string |  | Menu ID. A fixed name for Open in Menu links (#menu=features). Empty = the Text. |
| `content.general.link_parent` | boolean | `false` | Link Parent Item. The text becomes a link to its own page. The arrow opens the dropdown. |
| `content.general.url` | `{type: "url", url}` |  | URL. Only when content.general.link_parent is set. |
| `content.general.trigger` | `"both"` Hover or Click, `"hover"` Hover, `"click"` Click | `"both"` | Open On |
| `content.general.visibility` | `"Default"` Always, `"hide-on-desktop"` Mobile only, `"hide-on-mobile"` Desktop only | `"Default"` | Visibility |
| `content.panel.width` | string |  | Width. A size in px, or the selector of an element to match its width. For full width, enter #dwc-header. Empty = the DWC Nav Mega Menu Width. |
| `content.panel.inner_width` | `{number, unit, style}` | CSS: 100% | Inner Width. Maximum width of the content inside the panel. |
| `content.panel.alignment` | `"default"` Header Center, `"left"` Left, `"center"` Center, `"right"` Right | `"default"` | Content Alignment. Header Center: the panel is centred on the header. Left, Center, Right: lines the panel up with its menu item. |
| `content.panel.bg` | string (color) | CSS: var(--white, #fff) | Background |
| `content.panel.inline_padding` | `{number, unit, style}` | CSS: 0px | Inline Padding. Space inside the panel, left and right of your content. Per breakpoint: an object keyed by breakpoint id. |
| `content.panel.block_padding` | `{number, unit, style}` | CSS: 0px | Block Padding. Space inside the panel, above and below your content. Per breakpoint: an object keyed by breakpoint id. |
| `content.mobile_behaviour.submenu_reveal` | `"default"` Default, `"expand"` Accordion, `"slide"` Slide | `"default"` | Submenu Reveal (mobile). Default: uses DWC Nav > Mobile Menu > Submenu Reveal. |
| `content.mobile_behaviour.breakout` | boolean | `false` | Breakout. On mobile, this mega menu opens from the header instead of inside the mobile menu. |
| `content.mobile_behaviour.fill_screen` | boolean | `false` | Fill Screen. While the panel is open on mobile, it reaches the bottom of the screen. With Submenu Reveal: Slide it already does. Only when content.mobile_behaviour.breakout is set. |
| `content.builder.keep_open` | boolean | `false` | Keep Open. Keeps this panel open in the builder while you style the DWC Nav or other elements. Selecting the panel or anything in it already opens it. Builder only: no effect on the live site. |
| `design.layout_v2` | Breakdance layout preset (see get-element-schemas) | | Content Layout |
| `design.arrow.no_arrow` | boolean | `false` | No Arrow |
| `design.arrow.arrow_icon` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | Custom Arrow Icon. Replaces the down arrow. Only when design.arrow.no_arrow is not set. |
| `design.appearance.appearance` | `"default"` Text, `"button"` Button, `"icon"` Icon | `"default"` | Appearance. Button: a pill with the text. Icon: a round icon, for example a search or cart icon. Both sit at the end of the menu. |
| `design.appearance.button.bg` | string (color) | CSS: var(--black, #000) | Background. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.color` | string (color) | CSS: var(--white, #fff) | Text Color. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.hover_bg` | string (color) | CSS: var(--black, #000) | Hover Background. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.hover_color` | string (color) | CSS: var(--white, #fff) | Hover Text Color. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.inline_padding` | `{number, unit, style}` | CSS: 1.5rem | Inline Padding. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.block_padding` | `{number, unit, style}` | CSS: 1rem | Block Padding. Only when design.appearance.appearance equals "button". |
| `design.appearance.button.mobile_width` | `{number, unit, style}` | CSS: 200px | Width On Mobile. The button width in the mobile menu. Only when design.appearance.appearance equals "button". |
| `design.appearance.icon.icon` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | Icon. The icon in the round button, for example a search or bag icon. Empty = the Custom Arrow Icon (Design > Arrow), else a down arrow. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.bg` | string (color) | CSS: var(--black, #000) | Background. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.hover_bg` | string (color) | CSS: var(--black, #000) | Hover Background. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_color` | string (color) | CSS: var(--white, #fff) | Icon Color. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_hover_color` | string (color) | CSS: var(--white, #fff) | Icon Hover Color. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.icon_size` | `{number, unit, style}` | CSS: 0.875rem | Icon Size. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.diameter` | `{number, unit, style}` | CSS: 2.8125rem | Button Diameter. The width and height of the round button. Only when design.appearance.appearance equals "icon". |
| `design.appearance.icon.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when design.appearance.appearance equals "icon". |

## DWC Mobile Toggle

Element type: `DWCMegaMenuPro\DWCMobileToggle`

Goes: anywhere.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.icon.hamburger` | `"Default"` Classic, `"two-line-squeeze"` Two-line squeeze, `"two-line-spin"` Two-line spin, `"two-line-collapse"` Two-line collapse, `"three-line-spin"` Three-line spin, `"three-line-collapse"` Three-line collapse, `"three-line-arrow"` Three-line arrow | `"Default"` | Hamburger Icon. The icon and how it animates into a close icon. |
| `content.icon.style` | `"Default"` Classic, `"techno"` Techno | `"Default"` | Toggle Style. Techno: the lines have different lengths. Only when content.icon.hamburger equals "Default". |
| `content.icon.equalize` | boolean | `false` | Equalize Toggle Lines. All three lines of the icon have the same length. Off: each line is shorter than the one above it. Only when content.icon.hamburger equals "Default" and content.icon.style not equals "techno". |
| `content.icon.flip` | boolean | `false` | Flip. Mirrors the icon and puts the label on the other side. |
| `content.label.enable` | boolean | `false` | Enable. Text next to the icon. |
| `content.label.mode` | `"Open/Close"` Open/Close, `"Menu"` Menu | `"Open/Close"` | Label Mode. Open/Close: different text when the menu is open. Menu: the same text. Only when content.label.enable is set. |
| `content.label.open_text` | string | `"Menu"` | Open Text. Shown while the menu is closed. Only when content.label.enable is set. |
| `content.label.close_text` | string | `"Close"` | Close Text. Shown while the menu is open. Only when content.label.enable is set and content.label.mode not equals "Menu". |
| `content.label.fit_width` | boolean | `true` | Fit Label To Text. The label resizes to fit the open or close text, with an animation, as the menu opens and closes. Off: the label keeps the width of the open text. Only when content.label.enable is set and content.label.mode not equals "Menu". |
| `content.behaviour.target` | string |  | Target Nav. The menu this toggle opens, when the page has more than one. Empty = the DWC Nav on the page. |
| `content.behaviour.aria_label` | string | `"Open Menu"` | Aria Label. What screen readers announce for the toggle. |
| `content.behaviour.always_visible` | boolean | `false` | Always Visible. Shows the toggle on desktop too, and keeps it above a fullscreen mobile menu. |
| `design.icon.size` | `{number, unit, style}` | CSS: 2.1875rem | Size |
| `design.icon.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.icon.hover_color` | string (color) | CSS: var(--primary, crimson) | Hover Color |
| `design.pill.pill` | boolean | `false` | Pill Shape. Puts the icon on a pill or circle background. |
| `design.pill.border_width` | `{number, unit, style}` | CSS: 1px | Border Width. Only when design.pill.pill is set. |
| `design.pill.border_style` | `"solid"` Solid, `"dashed"` Dashed, `"dotted"` Dotted, `"double"` Double, `"none"` None | CSS: solid | Border Style. Empty: solid. Only when design.pill.pill is set. |
| `design.pill.border_color` | string (color) |  | Border Color. Only when design.pill.pill is set. |
| `design.pill.bg` | string (color) | CSS: rgb(236 236 236) | Background. Only when design.pill.pill is set. |
| `design.pill.padding_inline` | `{number, unit, style}` | CSS: 0.75rem | Inline Padding. Left and right. Only when design.pill.pill is set. |
| `design.pill.padding_block` | `{number, unit, style}` |  | Block Padding. Top and bottom. Only when design.pill.pill is set. |
| `design.pill.radius` | `{number, unit, style}` | CSS: 50vw | Radius. Only when design.pill.pill is set. |
| `design.pill.aspect_ratio` | string | CSS: initial | Aspect Ratio. Only when design.pill.pill is set. |
| `design.pill.icon_size` | `{number, unit, style}` | CSS: 16px | Icon Size. Size of the icon inside the pill. Only when design.pill.pill is set. |
| `design.label.font_size` | `{number, unit, style}` | CSS: 1rem | Font Size. Only when content.label.enable is set. |
| `design.label.color` | string (color) | CSS: #000 | Color. Only when content.label.enable is set. |
| `design.label.gap` | `{number, unit, style}` | CSS: 0.5rem | Gap. Space between the icon and the label. Only when content.label.enable is set. |

## DWC Tabbed Nav

Element type: `DWCMegaMenuPro\DWCTabbedNav`

Goes: anywhere.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.tabbed_hero.enable` | boolean | `false` | Enable. On a page: a hero section. Add a DWC Tab Hero inside this DWC Tabbed Nav for the hero content. In a header dropdown: a compact panel that shows only the tabs until one opens, no DWC Tab Hero needed. No tab is open at first, and a tab closes when the mouse leaves. |
| `content.tabbed_hero.match_width` | boolean | `false` | Match Dropdown Width. In your header, the menu item that opens this dropdown is as wide as the tab list. Only when content.tabbed_hero.enable is set. |
| `content.behaviour.open_tabs_on` | `"inherit"` Default, `"hover"` Hover, `"click"` Click | `"inherit"` | Open Tabs On. Default: follows Open On of the DWC Mega Menu this sits in. |
| `content.behaviour.open_first_tab` | `"true"` Yes, `"false"` No | `"true"` | Open First Tab. Shows the first tab when the menu opens. Only when content.tabbed_hero.enable is not set. |
| `content.behaviour.open_first_tab_hero` | `"true"` Yes, `"false"` No | `"false"` | Open First Tab. Shows the first tab when the menu opens. Only when content.tabbed_hero.enable is set. |
| `content.behaviour.close_on_mouseout` | `"true"` Yes, `"false"` No | `"false"` | Close On Mouse Out. Closes the open tab when the mouse leaves. Only when content.tabbed_hero.enable is not set. |
| `content.behaviour.close_on_mouseout_hero` | `"true"` Yes, `"false"` No | `"true"` | Close On Mouse Out. Closes the open tab when the mouse leaves. Only when content.tabbed_hero.enable is set. |
| `content.mobile.slide_in` | `"true"` Slide In, `"false"` Accordion | `"true"` | Mobile Layout. Slide In: a tab slides in with a back button. Accordion: tabs open in place. In a mega menu, tabs follow the menu's Submenu Reveal instead. Only when content.tabbed_hero.enable is not set. |
| `content.mobile.slide_in_hero` | `"true"` Slide In, `"false"` Accordion | `"false"` | Mobile Layout. Slide In: a tab slides in with a back button. Accordion: tabs open in place. In a mega menu, tabs follow the menu's Submenu Reveal instead. Only when content.tabbed_hero.enable is set. |
| `content.mobile.hero_position` | `"below"` Below Tabs, `"above"` Above Tabs | `"below"` | Hero Position. Where the hero sits on mobile. Only when content.tabbed_hero.enable is set. |
| `content.mobile.back_text_mode` | `"inherit"` Default, `"title"` Tab name, `"custom"` Custom | `"inherit"` | Back Text. For tabs that slide in. Default: follows DWC Nav > Back Button > Back Text. |
| `content.mobile.custom_back_text` | string | `"Back"` | Custom Back Text. Only when content.mobile.back_text_mode equals "custom". |
| `design.layout.tab_list_align` | `"top"` Top, `"center"` Center, `"bottom"` Bottom | `"top"` | Tab List Align. Where the tabs sit in the tab list. |
| `design.layout.fit_content` | `"false"` Off, `"true"` First level, `"true-all"` All levels | `"false"` | Fit Content. The tab list is only as tall as its tabs. All levels: tabbed navs inside tabs too. |
| `design.layout.tab_list_width` | `{number, unit, style}` | CSS: 15.625rem | Tab List Width |
| `design.layout.content_reveal` | `"none"` None, `"fade-in"` Fade in, `"wipe"` Wipe | `"none"` | Content Reveal. How a tab's content appears. |
| `design.tab_list.bg` | string (color) | CSS: rgb(0 0 0 / 4%) | Background |
| `design.tab_list.inline_padding` | `{number, unit, style}` | CSS: 0px | Inline Padding. Space left and right of the tab list on desktop. |
| `design.tab_list.mobile_inline_padding` | `{number, unit, style}` | CSS: 0px | Mobile Inline Padding. Space left and right of the tab list in the mobile layout. |
| `design.tab_list.block_padding` | `{number, unit, style}` | CSS: 1.75rem | Block Padding |
| `design.tabs.color` | string (color) | CSS: var(--black, #000) | Color |
| `design.tabs.font_size` | `{number, unit, style}` | CSS: 0.875rem | Font Size |
| `design.tabs.font_weight` | string | CSS: 500 | Font Weight |
| `design.tabs.inline_padding` | `{number, unit, style}` | CSS: var(--menu-item-inline-padding, 0.75rem) (DWC Nav > Menu Items > Inline Padding) | Inline Padding |
| `design.tabs.block_padding` | `{number, unit, style}` | CSS: 0.75rem | Block Padding |
| `design.tabs.radius` | `{number, unit, style}` | CSS: 0px | Radius |
| `design.tabs.active_color` | string (color) | CSS: var(--black, #000) | Active Color. The open tab, and a tab you hover. |
| `design.tabs.active_bg` | string (color) | CSS: var(--white, #fff) | Active Background. Also the content background and the Bleed color, unless you set those. |
| `design.arrow_icon.arrow_color` | string (color) | CSS: gray | Arrow Color |
| `design.arrow_icon.arrow_size` | `{number, unit, style}` | CSS: 1rem | Arrow Size |
| `design.arrow_icon.icon_size` | `{number, unit, style}` | CSS: 1.5rem | Icon Size. The icon before a tab's name (DWC Tab > Label Icon). |
| `design.arrow_icon.icon_gap` | `{number, unit, style}` | CSS: 0.75rem | Icon Gap |
| `design.arrow_icon.icon_color` | string (color) | CSS: currentColor | Icon Color. SVG icons that use the text color. Empty = the tab's text color. |
| `design.content.bg` | string (color) | CSS: var(--tab-list-item-active-bg) (Tabs > Active Background) | Background |
| `design.content.padding` | `{number, unit, style}` | CSS: 1.75rem | Padding. Space around a tab's content on desktop. |
| `design.content.mobile_padding` | `{number, unit, style}` | CSS: var(--tab-list-item-inline-padding) (Tabs > Inline Padding) | Mobile Padding. Space around a tab's content in the mobile layout. |
| `design.content.height` | `{number, unit, style}` | CSS: 12.5rem | Height. Height of the tab area until the tabs have loaded. After that it fits the open tab. |
| `design.content.width` | `{number, unit, style}` | CSS: 100% | Width. Width of a tab's content. A Tabbed Hero uses 70%. |
| `design.divider.divider` | boolean | `false` | Divider. A line between the tab list and the content. |
| `design.divider.color` | string (color) | CSS: rgb(0 0 0 / 20%) | Color. Only when design.divider.divider is set. |
| `design.divider.width` | `{number, unit, style}` | CSS: 1px | Width. Only when design.divider.divider is set. |
| `design.divider.inset` | `{number, unit, style}` | CSS: 0px | Inset. Space above and below the line. Only when design.divider.divider is set. |
| `design.bleed.bleed` | boolean | `true` | Bleed. The open tab's background runs into the content, so the two look joined. |
| `design.bleed.bg` | string (color) | CSS: var(--tab-list-item-active-bg) (Tabs > Active Background) | Background. Empty = the tabs' Active Background. Only when design.bleed.bleed is set. |
| `design.bleed.height` | `{number, unit, style}` | CSS: 2.75rem | Height. Match it to your tab height. Only when design.bleed.bleed is set. |
| `design.mobile_back.color` | string (color) | CSS: var(--black, #000) | Text Color. Empty: in the menu, the DWC Nav back button color. On a page, the tabs' Active Color. |
| `design.mobile_back.bg` | string (color) | CSS: var(--mobile-menu-bg) (DWC Nav > Mobile Menu > Background) | Background. Empty: in the menu, the mobile menu background. On a page, the tab content background. |

## DWC Tab List

Element type: `DWCMegaMenuPro\DWCTabList`

Goes: direct child of DWCTabbedNav.

No properties.

## DWC Tab

Element type: `DWCMegaMenuPro\DWCTab`

Goes: direct child of DWCTabList.

| Path | Value | Default | Notes |
| --- | --- | --- | --- |
| `content.general.text` | string | `"Tab"` | Text. The tab's name. Add the tab's content as child elements. |
| `content.general.menu_id` | string |  | Menu ID. A fixed name for Open in Menu links (#menu=phones). Empty = the Text. |
| `content.general.link_tab` | boolean | `false` | Link Tab. The name becomes a link. The arrow next to it still opens the tab. |
| `content.general.url` | `{type: "url", url}` |  | Link. Only when content.general.link_tab is set. |
| `content.label_icon.type` | `"none"` None, `"svg"` SVG, `"image"` Image | `"none"` | Icon. An icon before the tab's name. |
| `content.label_icon.svg` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | SVG. Only when content.label_icon.type equals "svg". |
| `content.label_icon.text_color` | boolean | `true` | Use Text Color. The SVG takes the tab's text color, also on hover and when open. Off: it keeps its own colors. Only when content.label_icon.type equals "svg". |
| `content.label_icon.image` | `{id}` or `{id: -1, url}` |  | Image. Keeps its own colors. Only when content.label_icon.type equals "image". |
| `content.arrow.custom` | boolean | `false` | Custom Arrow. Replaces the arrow at the end of the tab. |
| `content.arrow.svg` | `{slug: "custom", name, iconSetSlug: "custom", svgCode: "<svg…>"}` |  | Arrow Icon. Only when content.arrow.custom is set. |
| `content.builder.show_content` | boolean | `false` | Show Content. Keeps this tab open in the builder while you style the DWC Tabbed Nav or DWC Nav around it. Selecting the tab or anything in it already opens it. Builder only: no effect on the live site. |

## DWC Tab Hero

Element type: `DWCMegaMenuPro\DWCTabHero`

Goes: direct child of DWCTabbedNav.

No properties.
