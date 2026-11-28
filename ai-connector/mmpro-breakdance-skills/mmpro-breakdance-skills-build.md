# Build recipes

Element types are written as in JSON (`"DWCMegaMenuPro\\DWCNav"`).

## IDs

- `edit-post` returns the ID of every inserted element. Inserts in one call get consecutive IDs, so a later insert in the same call may use an earlier one as `parent_id`.
- `get-post-tree` shows `_nextNodeId`: the ID the next insert gets.
- After `html-to-page`, read the new IDs from `get-post-tree`; `inserted_element_ids` lists only the top-level ones.

## Find the header

- Existing header: `search-posts` with `post_type: "breakdance_header"`. Ask the user which one if there is more than one, then `get-post-tree`.
- New header: `create-template` with `post_type: "breakdance_header"`, `template_type: "everywhere"`, and `disabled: true` until the user says to switch it on.
- Header for one page only (for example a test page): `template_type: "page"`, `rule_groups: [[{"ruleSlug": "post-dropdown-page", "operand": "is", "value": ["<page id>"]}]]`.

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

## Dropdown

```json
{"op": "insert", "payload": {"element_type": "DWCMegaMenuPro\\DWCDropdown", "parent_id": NAV,
  "properties": {"content": {"general": {"text": "Services"}}}}}
```

Then insert DWC Menu Items (and DWC Dropdowns for a deeper level) with `parent_id` = the dropdown.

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
