---
icon: table-list
---

# Tabbed Navigation

Tabs down the side, with each tab's content next to them. Use it in a mega menu, for example a shop menu with one tab per category, or on a page as a tabbed hero section.

***

## The elements

```
DWC Tabbed Nav
├── DWC Tab List
│   ├── DWC Tab     "Phones"     the tab's content goes inside the DWC Tab
│   ├── DWC Tab     "Laptops"
│   └── DWC Tab     "Audio"
└── DWC Tab Hero                 only for a Tabbed Hero on a page
```

A new **DWC Tabbed Nav** comes with a **DWC Tab List** and three **DWC Tabs**.

***

## Tabs in a mega menu

1. Add a **DWC Tabbed Nav** inside a **DWC Mega Menu**.
2. Select each **DWC Tab** and set its **Text** in **Content > General**.
3. Add the tab's content inside the **DWC Tab**: columns of links, images, a Posts List.
4. Add more tabs inside the **DWC Tab List**.

On desktop, hovering a tab opens it. **Open Tabs On** (DWC Tabbed Nav > Content > Behaviour) follows the mega menu's **Open On**, or set **Hover** or **Click**.

On mobile, the tabs follow the mega menu's **Submenu Reveal**: with **Slide** a tab slides in with a back button; with **Accordion** it opens in place.

You can put a DWC Tabbed Nav inside a DWC Tab, for tabs within a tab.

### Tab extras

On a **DWC Tab**:

* **Label Icon**: an icon or image before the tab's name.
* **Link Tab**: the name links to a page. The arrow still opens the tab.
* **Custom Arrow**: your own icon instead of the arrow.
* **Menu ID**: a fixed name for [Open in Menu](open-in-menu.md) links, for example `#menu=shop/phones`.

***

## Tabbed Hero on a page

A hero section with tabs on the left and your hero content on the right. Hovering a tab shows its content over the hero. When the mouse leaves, the hero comes back.

1. Add a **DWC Tabbed Nav** to a page section.
2. Turn on **Content > Tabbed Hero > Enable**.
3. Add a **DWC Tab Hero** inside the DWC Tabbed Nav, next to the DWC Tab List.
4. Put your hero content inside the DWC Tab Hero: a heading, text, buttons.

In the builder, a dashed box shows where the hero goes until you add the DWC Tab Hero.

On mobile, the hero sits below the tabs. Change it with **Content > Mobile > Hero Position**.

***

## Compact dropdown in the header

Turn on **Tabbed Hero > Enable** on a DWC Tabbed Nav inside a DWC Mega Menu to get a compact panel: only the tab list drops down, and a tab's content opens next to it on hover. It needs no DWC Tab Hero.

Turn on **Match Dropdown Width** to make the menu item as wide as the tab list.

***

## Styling

On the **DWC Tabbed Nav**, in the Design tab:

| Section | What it styles |
| --- | --- |
| **Layout** | Tab list width, where the tabs sit, and how content appears (**Fade in** or **Wipe**). |
| **Tab List** | Background and padding of the tab list. |
| **Tabs** | Text, padding, and the open tab's **Active Color** and **Active Background**. |
| **Arrow & Icon** | The arrow and the label icons. |
| **Content** | Background, padding and width of the tab content. |
| **Divider** | A line between the tabs and the content. |
| **Bleed** | The open tab's background runs into the content, so they look joined. On by default. |
| **Mobile Back Button** | The back button of tabs that slide in. |

***

## Editing tabs in the builder

* Click a tab to show it. Click outside the tabbed nav to close it.
* Selecting a DWC Tab, or anything inside it, shows that tab.
* **DWC Tab > Content > Builder > Show Content** keeps a tab open while you style the DWC Tabbed Nav around it.
