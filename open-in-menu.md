---
icon: hand-pointer
---

# Open in Menu

A link or button anywhere on your site can open a menu in your header. For example, a "See all features" button that opens your Features mega menu, or a "Shop by category" link that opens your shop menu on the right tab.

* **On desktop**, the dropdown opens. If the header is scrolled out of view, the page scrolls up to it first.
* **On mobile and in Offcanvas Mode**, the mobile menu opens and the submenu slides in.

There's nothing to turn on. Try it on your live site.

***

## Open a menu with a link

In the link's URL field, type `#menu=` and then the menu item's name.

| URL | What it opens |
| --- | --- |
| `#menu=features` | The **Features** dropdown or mega menu |
| `#menu=use-cases` | The **Use cases** dropdown |
| `#menu=shop/phones` | The **Shop** mega menu, on its **Phones** tab |
| `/pricing/#menu=docs` | The Pricing page. Once it loads, the **Docs** menu opens. |

This works in any link field: a Button, a Text Link, a Container Link, a DWC Menu Item, and the menus under **Appearance > Menus** in WordPress. It works inside a mega menu too, for example a promo in Features that opens Docs.

### The menu item's name

The name is the **Text** of the DWC Dropdown, DWC Mega Menu or DWC Tab, in lowercase, with a dash between words.

| Text | Name |
| --- | --- |
| Features | `features` |
| Use cases | `use-cases` |
| Shop & Gifts | `shop-gifts` |

Anything that isn't a letter or a number becomes one dash.

***

## Open a tab or a submenu

Add the next name after a slash. Each name is one level deeper.

| Name | What it opens |
| --- | --- |
| `shop/phones` | The **Phones** tab inside the **Shop** mega menu |
| `resources/guides` | A DWC Dropdown called **Guides**, inside the **Resources** dropdown |

***

## Give a menu item a fixed name

The name comes from the text, so a link stops working if you rename the item. To avoid that, set a **Menu ID** (**Content > General > Menu ID**) on the DWC Dropdown, DWC Mega Menu or DWC Tab, for example `features`.

Links can then use that name, whatever the item's text says. Use it too when two items have the same text.

A Menu ID works on its own: you don't need the levels around it. If the **Phones** tab has the Menu ID `phones`, the link `#menu=phones` opens the **Shop** mega menu on that tab.

***

## Open a menu from any element

Add the attribute `data-open-in-menu` to the element, with the menu item's name as its value, for example `features`. In Breakdance: select the element, open **Advanced > Attributes** and add it there.

Use a link when you can. Keyboard users can reach a link, but not a plain Div.

***

## Open a menu with JavaScript

```js
window.dwcMegaMenu.openInMenu('shop/phones');
```
