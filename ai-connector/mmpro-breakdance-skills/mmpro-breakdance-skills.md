---
name: mmpro-breakdance
description: Build and edit headers made with Mega Menu Pro + Header Builder for Breakdance (the DWC elements, slugs DWCMegaMenuPro\*) through the Breakdance MCP. Use for any header, menu, mega menu, dropdown, mobile menu, sticky header or Tabbed Navigation work on a site where get-element-slugs lists DWCMegaMenuPro elements.
---

# Mega Menu Pro + Header Builder for Breakdance

Files:
- Rules (this file). Read it first.
- Build: step-by-step recipes for every task.
- Reference: every element's property paths, values and defaults.

On a site with Mega Menu Pro 1.1.0 or newer, get them with the `dwc-mega-menu-pro-get-skill` tool: no arguments for the rules, `part: "build"`, `part: "reference"` with `element` (for example `"DWC Nav"`). As local files they are `mmpro-breakdance-skills.md`, `mmpro-breakdance-skills-build.md` and `mmpro-breakdance-skills-reference.md`.

## Before the first build or edit call

1. Call `get-instructions` (the Breakdance MCP requires it).
2. Call `get-element-slugs`. No `DWCMegaMenuPro\` slugs means the plugin is not active, or its license key is not active (the MCP then hides the DWC elements and `edit-post` rejects them as "Unknown or hidden element_type"). Tell the user to check **Plugins** and **Settings > Mega Menu Pro**, and stop.

## Rules

- Use a DWC setting when one does the job: check the reference first. Build with other elements, classes or CSS only when no DWC setting does it.
- Build headers, menus, mega menus, dropdowns, mobile menus and tabs with the DWC elements. Do not build them from Containers, MenuBuilder, Tabs or html-to-page markup, and do not use the Breakdance `mega-menus` skill's patterns for them.
- Content inside a DWC Mega Menu or a DWC Tab is normal Breakdance content: build it with `html-to-page` (parent_id = the DWC Mega Menu or DWC Tab), or with `edit-post` inserts.
- `edit-post` does not enforce the nesting rules below. Check every parent before an insert, and check the tree with `get-post-tree` after each batch.
- An `edit-post` insert creates no default children. Insert every child yourself, level by level.
- Set properties only with paths from the reference or `get-element-schemas`. Dropdown and button values are the value strings (`"both"`), not the labels.
- Leave a property out to keep its default. Do not write defaults.
- Space the top-level menu items with DWC Nav `design.items.inline_padding`, and keep `design.items.gap` at 0, so the items' hover areas touch. A gap leaves dead space between items: Adaptive Height and Stripe Style then close and reopen as the pointer crosses it. Use a gap only when the items need visible separation, for example items with their own background color.
- Give a DWC element a CSS class with `meta.classes`: a list of class ids from `get-css-selectors`. Create the class first with `insert-stylesheet`, then `{"op": "update", "payload": {"element_id": ID, "properties": {"meta": {"classes": ["<class id>"]}}}}`.
- Mega Menu Pro adds shared classes for mega menu content to the site: `dwc-mmp-*` (wireframe) and `dwc-fd-*` (full designs). Find them with `get-css-selectors` and reuse them before you create new classes. A `dwc-fd-*` design takes its colours from a `dwc-fd-scheme-*` class on an outer element. Never edit these classes: menus already on the site use them. For a different look, add your own class next to them.
- A search field goes in the HTML as `<div bd-woo="search"></div>` (the Breakdance instructions forbid a hand-built `<input>`). Set it up with "Search field" in the build file.
- DWC elements have no font-family or letter-spacing setting. To set the header font, create a class with `insert-stylesheet` (font-family, letter-spacing) and add it to the DWC Header's `meta.classes`. The text in the header inherits it.
- A header has one DWC Header and one DWC Menu Row. Extra rows are DWC Header Rows.
- Never edit a header the user did not name. When a site has more than one header, ask which one.

## Nesting

| Element | Parent |
| --- | --- |
| DWC Header | root (parent_id 1) of a `breakdance_header` post |
| DWC Menu Row, DWC Header Row | DWC Header |
| DWC Nav | DWC Menu Row (or any element inside it) |
| DWC Menu Item | DWC Nav or DWC Dropdown |
| DWC Dropdown | DWC Nav or DWC Dropdown |
| DWC Mega Menu | DWC Nav |
| DWC Logo, DWC Mobile Toggle | any element in the header, normally the DWC Menu Row |
| DWC Tabbed Nav | DWC Mega Menu, DWC Tab, or any element on a page |
| DWC Tab List, DWC Tab Hero | DWC Tabbed Nav |
| DWC Tab | DWC Tab List |

## Behaviour that is not visible in the tree

- Stripe Style, Adaptive Height and Liquid Glass run on the live site only: ask the user to check them there.
- A DWC Menu Item with `content.link.custom` true shows its child elements instead of Text and Link.
- Mobile: the menu becomes the mobile menu at `DWCNav content.mobile.breakpoint` and below. `content.offcanvas.offcanvas` true uses the mobile menu on every screen size.
- Tabbed Navs inside a DWC Mega Menu follow the Mega Menu's (else the DWC Nav's) Submenu Reveal on mobile; their own `content.mobile.slide_in` applies only on a page.
- DWC Nav `content.advanced.gutter` (default 25) keeps every panel that far from the screen edge, so a `#dwc-header` panel is narrower than the screen. Set it to 0 for full-width panels.
- Mega menu panel padding (`content.panel.inline_padding`) sits inside the inner width (DWC Nav `design.mega.inner_width`, or the Mega Menu's `content.panel.inner_width`). For 980px of content with 48px padding, set the inner width to 1076px.
- `design.layout_v2.h_vertical_at` takes a breakpoint id, for example `"breakpoint_phone_landscape"`. The columns stack at that breakpoint and below.
- Sticky/Overlay States `svg` colors also color Icon menu items (`design.appearance.appearance` `"icon"`), on desktop and when moved into the header on mobile.
- DWC Header `design.header.blur` blurs the page behind the header at all times, so it shows only through a translucent background. For a blur that appears after scrolling, use an opaque `design.header.bg` and a translucent `design.sticky.bg`.
- No "Back" text in mobile submenus: DWC Nav `content.back_button.hide_back_text` true and `content.advanced.tooltips` false. The swipe tip also says "back to".

## Verify

1. `get-post-tree`: check element types, parents and order.
2. `preview-post` with `post_id` = the header template and `context_post_id` = a page it shows on. Don't use `include_header_footer` on the page: it can render another header. The result is about 80 KB because DWC Nav prints its CSS inline. Search it (menu texts, links, `data-` attributes) instead of reading it whole.
   - `get-post-tree` and `get-instructions` are large too (about 65 to 75 KB for a full header). Search the output for what you need instead of reading it whole.
   - In a browser, the header background and blur sit on each row (DWC Menu Row and DWC Header Rows), not on `#dwc-header`. At a phone width the blur is on each row's `::before`. With `all_rows`, `merge_rows` and no `row_gap`, the card's shadow and Liquid Glass are on `#dwc-header::before`, and the rows have none of their own.
3. `preview-post` shows the HTML only. It cannot show hover, open panels, Adaptive Height, the mobile menu, breakout items or sticky behaviour. If you have a browser tool, open the live page at a desktop and a phone width and check them there. Otherwise tell the user exactly what to check. Never claim they work from the tree or the HTML.
