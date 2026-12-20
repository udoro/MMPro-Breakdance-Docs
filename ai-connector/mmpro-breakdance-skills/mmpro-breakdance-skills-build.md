# Build recipes

Element types are written as in JSON (`"DWCMegaMenuPro\\DWCNav"`).

## IDs

- `edit-post` returns the ID of every inserted element. Inserts in one call get consecutive IDs, so a later insert in the same call may use an earlier one as `parent_id`.
- `get-post-tree` shows `_nextNodeId`: the ID the next insert gets.
- After `html-to-page`, read the new IDs from `get-post-tree`; `inserted_element_ids` lists only the top-level ones.

## Find the header

- Existing header: `search-posts` with `post_type: "breakdance_header"`. Ask the user which one if there is more than one, then `get-post-tree`.
- New header: `create-template` with `post_type: "breakdance_header"`, `template_type: "everywhere"`, and `disabled: true` until the user says to switch it on.
- Header for one page only (for example a test page): `template_type: "page"`, `disabled: false`, `rule_groups: [[{"ruleSlug": "post-dropdown-page", "operand": "is", "value": ["<page id>"]}]]`.

## Build a header

One call. Replace `H` with the DWC Header's ID (the first returned ID) and count on from it:

```json
[
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCHeader"}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCMenuRow", "parent_id": H,
    "properties": {"design": {"layout_v2": {"layout": "horizontal",
      "h_align": {"breakpoint_base": "space-between"}, "h_vertical_align": {"breakpoint_base": "center"}}}}}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCLogo", "parent_id": H+1}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCNav", "parent_id": H+1}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCMobileToggle", "parent_id": H+1}}
]
```

The DWC Menu Row has no default layout: without `layout_v2` its logo, nav and toggle stack or wrap.

When `H` is unknown, insert the DWC Header alone first, then the rest with its returned ID.

## Menu items

```json
{"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCMenuItem", "parent_id": NAV,
  "properties": {"content": {"link": {"text": "Home", "link": {"type": "url", "url": "/"}}}}}}
```

## CTA buttons

A header button (Sign up, Log in, Book a call) is the DWC Nav's last DWC Menu Item. Never add a separate button element to the DWC Menu Row.
- DWC Nav `content.cta.last_item_button`: `"true"` (last item), `"true-2"` or `"true-3"`.
- `content.cta.non_button_alignment` `"center"`: the other items in the middle, the buttons at the end.
- Colours, padding, radius: DWC Nav `design.cta.cta1.*` (`cta2`, `cta3` for the others).
- Next to the menu button on mobile: the button's DWC Menu Item `content.relocation.mode` `"breakout"`. Set `content.relocation.return_bp` `"breakpoint_phone_portrait"` to put it back in the mobile menu on phones, where the logo, the button and the menu button don't fit in one row. Space before the menu button: DWC Nav `design.mobile_cta.breakout_gap`.

## Dropdown

```json
{"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCDropdown", "parent_id": NAV,
  "properties": {"content": {"general": {"text": "Services"}}}}}
```

Then insert DWC Menu Items (and DWC Dropdowns for a deeper level) with `parent_id` = the dropdown.

## WordPress menu

Use it when the site already has a menu under Appearance > Menus, or the user asks for one, instead of one DWC Menu Item per link.
- List the menus: `get-dropdown-options` with `DWCMegaMenuPro\DWCNav` and path `content.wp_menu.menu`. Write the option's `value` (the menu slug).
- No menu for the job, or the user asks for a new one: `dwc-mega-menu-pro-create-menu` with `name` and `items` (a flat list in menu order; `parent` is the index of an earlier item; each item takes `url`, `"#"` for a parent without its own page, or `page_id`; `new_tab` opens it in a new tab). Write the returned `menu` to `content.wp_menu.menu`. It only creates menus: changes to an existing menu are made in Appearance > Menus, so tell the user to make them there.
- DWC Nav: `content.wp_menu.enable: true` and `content.wp_menu.menu`: the slug. Items with sub-items become dropdowns, at any depth.
- `content.wp_menu.enable: false` takes the menu out and keeps the slug.
- `content.wp_menu.position`: `"before"` (default) or `"after"` the Nav's own children. Keep `"before"` when the Nav has a CTA DWC Menu Item, so Last Item Is Button still picks it.
- One dropdown from a WordPress menu: the same properties on a DWC Dropdown.
- WordPress items are not elements: edit-post can't change them; their text, links and order come from Appearance > Menus. Mega menus, badges, Relocation, Visibility and Menu ID need DWC elements: add them as children of the same Nav.

## Mega menu

1. Insert the DWC Mega Menu into the DWC Nav: `"properties": {"content": {"general": {"text": "Products"}}}`.
2. Build its content with `html-to-page`, `parent_id` = the DWC Mega Menu. Example: two link columns.

```html
<style>.mm-col { display: flex; flex-direction: column; gap: 8px; }</style>
<div class="mm-col"><h3>Software</h3><a href="/apps/">Apps</a><a href="/plugins/">Plugins</a></div>
<div class="mm-col"><h3>Hardware</h3><a href="/laptops/">Laptops</a><a href="/phones/">Phones</a></div>
```

`html-to-page` turns each class into a site-wide CSS class: start class names with the site's `css_prefix` (`get-css-selectors`).
Lay out the columns with the Mega Menu's `design.layout_v2`, not with an extra wrapper: for example `{"layout": "horizontal", "h_gap": {"breakpoint_base": {"number": 40, "unit": "px", "style": "40px"}}, "h_vertical_at": "breakpoint_phone_landscape"}` (other options: `get-element-schemas` with `paths: ["design.layout_v2"]`).
Width: DWC Mega Menu `content.panel.width` is a string: `"1200px"`, `"#dwc-header"` (full width) or a `.class`. DWC Dropdown `content.panel.width` is a size object `{number, unit, style}`.
Panel padding per breakpoint: `content.panel.inline_padding` and `block_padding` take the per-breakpoint shape shown under Settings.

## Icon items (search, bag)

A DWC Mega Menu (or DWC Dropdown) shown as a round icon:

```json
{"design": {"appearance": {"appearance": "icon", "icon": {
  "icon": {"slug": "custom", "name": "search", "iconSetSlug": "custom", "svgCode": "<svg ...></svg>"}}}}}
```

Color it with `design.appearance.icon.icon_color` (sets the SVG stroke).

On mobile, keep it in the header next to the menu button:
- `content.mobile_behaviour.breakout`: true.
- A full-screen panel with no back arrow: `content.mobile_behaviour.submenu_reveal` `"expand"` and `content.mobile_behaviour.fill_screen` true.
- Style the items in the header with DWC Nav `design.breakout.*`. `design.breakout.border_style` `"none"` removes the default border.
- DWC Nav `content.mobile.fade_header_items` true fades the logo and these items out while the mobile menu is open. `content.mobile.fade_in_items` true fades the menu items in as it opens.

## Search field

`<div bd-woo="search"></div>` becomes an `EssentialElements\SearchFormV2`. For a header search, update it with:

```json
{"content": {"content": {"limit_to_post_type": null, "placeholder": "Search"}},
 "design": {"input": {
   "borders": {"border": {"breakpoint_base": {
     "top": {"style": "none", "width": {"number": 0, "unit": "px", "style": "0px"}},
     "right": {"style": "none", "width": {"number": 0, "unit": "px", "style": "0px"}},
     "bottom": {"style": "none", "width": {"number": 0, "unit": "px", "style": "0px"}},
     "left": {"style": "none", "width": {"number": 0, "unit": "px", "style": "0px"}}}}},
   "padding": {"padding": {"breakpoint_base": {"left": {"number": 34, "unit": "px", "style": "34px"}}}}}}}
```

`limit_to_post_type` null searches every post type. The left padding keeps the text clear of the icon: use the icon size plus about 14px.

## Tabbed Navigation in a mega menu

One call, counting on from the DWC Mega Menu `M`:

```json
[
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCTabbedNav", "parent_id": M}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCTabList", "parent_id": M+1}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCTab", "parent_id": M+2,
    "properties": {"content": {"general": {"text": "Phones"}}}}},
  {"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCTab", "parent_id": M+2,
    "properties": {"content": {"general": {"text": "Laptops"}}}}}
]
```

Then fill each tab with `html-to-page`, `parent_id` = the DWC Tab.

Tabbed Hero on a page: insert the DWC Tabbed Nav into the page, set `content.tabbed_hero.enable` true, insert a DWC Tab List with DWC Tabs, and a DWC Tab Hero (parent = the DWC Tabbed Nav) holding the hero content.

## Overlay header

A header that floats over the first section, for example over a hero. DWC Header properties:

- `content.overlay.overlay_header` true. `content.overlay.overlay_mobile` true for phones too.
- `design.overlay.bg`: the background before scrolling, `"transparent"` or an rgba color. `design.overlay.active_bg`: the background while a dropdown is open or an item is hovered.
- Light text over a dark hero: `content.sticky.sticky_header` true, `design.sticky.special_styles` true, then the colors in `design.states.before` (before scrolling) and `design.states.after` (after).
- `content.builder.dark_background` true, so white items show in the builder.

Floating card: `design.overlay.width` (for example 1400px), `design.overlay.radius`, `design.overlay.inset_inline` and `design.overlay.inset_block` (space to the screen sides and top).

Shadow: `design.overlay.shadow`. With `content.liquid_glass.enable` true, `content.liquid_glass.shadow` replaces it: set that one instead.

Header rows (DWC Header Rows next to the DWC Menu Row):
- Only the DWC Menu Row takes the overlay width, radius, shadow and Liquid Glass border. The other rows stay full width.
- `design.overlay.all_rows` true gives every row the overlay look.
- `design.overlay.row_gap`: space between the rows, with or without `all_rows`.
- `design.overlay.merge_rows` true, with `all_rows` true and no `row_gap`: the rows join into one card, with only its outer corners rounded, one shadow and one piece of Liquid Glass. Otherwise each row is its own card.

Mobile:
- `content.overlay.see_through_mobile` is true by default: the rows stay see-through on phones. Set it to false only when the user wants every row solid (Header Background) while the menu slides in from the top (DWC Nav `content.mobile.slide_in` `"top"`).
- The radius on phones is at most 2rem.

First section padding (`content.overlay.offset_section_padding` true):
- The first section's top padding becomes `design.overlay.section_offset`: 165px when left out. It is one value for every screen size and does not follow the header height.
- Add up the header height: `inset_block` + each row + each `row_gap`. If the header is taller than 165px, or the content needs more space, set `section_offset` to fit the tallest header.
- A Section (`EssentialElements\Section`) keeps its own padding on top of it. A Container (`EssentialElements\Container`) loses its own top padding: put that space into `section_offset`.
- To skip it, add the attribute `data-no-padding` to the first section.

Sticky row hiding: with `design.overlay.inset_block` above 0, a row hidden by `content.sticky.scroll_down` `"hide-row-N"` still shows by the inset height. On a floating card, keep `"Default"`, or tell the user.

## Settings

`update` with the path from the reference:

```json
{"op": "update", "payload": {"element_id": HEADER, "properties": {"content": {"sticky": {"sticky_header": true}}}}}
```

Sizes are objects. Per-breakpoint sizes are keyed by breakpoint id (`get-breakpoints`):

```json
{"design": {"logo": {"height": {
  "breakpoint_base": {"number": 40, "unit": "px", "style": "40px"},
  "breakpoint_phone_portrait": {"number": 28, "unit": "px", "style": "28px"}}}}}
```

Logo as inline SVG: `content.logo.svg` (string). Logo image: `content.logo.image` `{"id": ATTACHMENT_ID}`.

## Move or remove

- Reorder: `move` with `position` (zero-based) under the same parent.
- Remove: `delete` (removes the whole subtree). Confirm with the user before deleting anything they built.
