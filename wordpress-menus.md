---
icon: list-tree
---

# WordPress Menus

Already have a menu under **Appearance > Menus** in WordPress? You can use it in your header. Its links become menu items, and its sub-menus become dropdowns, as many levels deep as the menu goes.

You keep editing the menu in WordPress. Every change shows up in the header straight away, with nothing to update in Breakdance.

***

## Add a WordPress menu to the DWC Nav

1. Select the **DWC Nav**.
2. Open the **Content > WordPress Menu** section.
3. Turn on the **Use WordPress Menu** toggle.
4. Pick your menu in the **Menu** dropdown.

That's it. The menu's items show up in the header.

To take the menu out again, turn the **Use WordPress Menu** toggle off. Your menu choice is kept, so turning it back on brings the same menu back.

The DWC Nav keeps any **DWC Menu Items**, **DWC Dropdowns** and **DWC Mega Menus** you add inside it. They show next to the WordPress menu items.

### Before or after your own items

The **Position** buttons decide where the WordPress menu items go:

* **Before** (the default): the WordPress items come first, then the elements you added. Use this to keep a "Get started" button as the last item, so the **Last Item Is Button** toggle still turns it into a button.
* **After**: the elements you added come first, then the WordPress items.

For example, a WordPress menu with **Home**, **Services** and **Company**, plus a DWC Mega Menu called **Products** and a DWC Menu Item called **Get started**, set to **Before**:

**Home · Services · Company · Products · Get started**

***

## Let your AI agent make the menu

No menu yet? Ask your AI agent to make one, for example: "Create a WordPress menu called Main Menu with Home, Services (with Web Design and Hosting under it) and Contact, and use it in the header." It creates the menu under **Appearance > Menus** and turns it on in the **DWC Nav**. It never changes a menu you already have: edit those in **Appearance > Menus**.

See [AI Connector](ai-connector/README.md) to connect your agent.

***

## Add a WordPress menu to one dropdown

A **DWC Dropdown** has the same **Content > WordPress Menu** section. The menu's items fill that dropdown, and its sub-menus open from inside it.

Use it when only part of your header comes from WordPress, for example a **Resources** dropdown that lists the links from a "Resources" menu.

***

## What carries over from WordPress

| In WordPress | In the header |
| --- | --- |
| A menu item | A menu item. |
| A menu item with sub-items | A dropdown. Its sub-items go inside it, at any depth. |
| A parent item with a real link | Its text links to that page. The arrow opens the dropdown. |
| A parent item linking to `#` or nothing | Its text only opens the dropdown. |
| **Open link in a new tab** | The link opens in a new tab. |
| **CSS Classes** | Added to the menu item. |
| **Title Attribute** and **Link Relationship (XFN)** | Added to the link. |
| The page you're on | Highlighted like any current page. On mobile, the menu opens on the submenu that holds it. |

Don't see the **CSS Classes** or **Open link in a new tab** fields? Open **Screen Options** at the top of the **Appearance > Menus** screen and tick them.

Open in Menu links work on these dropdowns too, by their text. For example, `#menu=services` opens the **Services** dropdown. See [Open in Menu](open-in-menu.md).

***

## Styling

WordPress menu items use the same styles as the DWC Menu Items and DWC Dropdowns you add yourself. Style them all at once in the **DWC Nav** settings: item colors, fonts, panel widths, backgrounds and the mobile menu.

Settings that belong to one element, such as a badge or a custom arrow icon on a single DWC Dropdown, aren't available for WordPress items. Each WordPress dropdown works like a new DWC Dropdown with its default settings.

***

## When to add DWC elements instead

Use a **DWC Mega Menu**, **DWC Menu Item** or **DWC Dropdown** for an item that needs:

* a mega menu, with columns, images or a Tabbed Nav,
* a badge, such as "New",
* a **Relocation** mode, for example to keep it in the header next to the toggle on mobile,
* the **Visibility** buttons, to show it on mobile only or desktop only,
* a fixed **Menu ID** text field (in **Content > General**), for Open in Menu links.

Mix them freely with a WordPress menu in the same DWC Nav.

***

## In the builder

The WordPress menu items show in the builder canvas, and their dropdowns open like the others. They aren't Breakdance elements, so clicking one selects the **DWC Nav** (or the **DWC Dropdown** that holds the menu). To change them, edit the menu under **Appearance > Menus**.
