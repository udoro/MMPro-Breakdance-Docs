---
icon: mobile-screen
---

# Mobile Menu

Below a breakpoint, the menu turns into a mobile menu: a panel that slides in when you tap the **DWC Mobile Toggle**. Submenus slide in as new panels, or open in place.

Most settings are on the **DWC Nav**, in **Content > Mobile Menu**.

***

## When the mobile menu starts

Set **Mobile Menu From** to a Breakdance breakpoint. At that breakpoint and below, the menu is the mobile menu. The default is **Tablet Landscape**.

***

## How it opens

| Setting | What it does |
| --- | --- |
| **Slide In Direction** | Where the panel comes from: **Right**, **Left**, **Top**, **Bottom**, a corner, or **Expand Down (from Header)**. |
| **Fullscreen Mobile Menu** | The panel covers the whole screen, above the header. |
| **Mobile Logo** | A logo at the top of the fullscreen menu. Empty = a copy of the DWC Logo. |
| **Swipe To Close** | Swipe to close the menu, or to go back from a submenu. |
| **Fade In Items** | The menu items fade in one after another as the menu opens. |
| **Fade Header Items While Open** | The logo and the items moved into the header fade out while the menu is open. The menu button stays. |

Style the panel in **DWC Nav > Design > Mobile Menu** (width, background, speed) and **Mobile Menu Items**.

***

## Submenus

**Submenu Reveal** sets how dropdowns and mega menus open in the mobile menu:

* **Slide**: the submenu slides in as a new panel, with a back button at the top.
* **Accordion**: the submenu opens below its item, and the items below move down.

A DWC Dropdown or DWC Mega Menu can use a different setting: **Content > Mobile Behaviour > Submenu Reveal (mobile)**.

### The back button

In **DWC Nav > Content > Back Button**:

* **Back Text**: **Back to parent** ("Back to Services") or **Dropdown title** ("Services").
* **Back To Home Menu Text**: the text in first-level submenus, `Main Menu` by default.
* **Hide Back Text**: only the arrow.

***

## The menu button

Select the **DWC Mobile Toggle**:

* **Content > Icon**: the icon and how it turns into a close icon.
* **Content > Label**: text next to the icon, such as **Menu** and **Close**.
* **Design > Pill**: puts the icon on a pill or circle background.
* **Always Visible**: shows the button on desktop too.
* **Target Nav**: which menu the button opens, when a page has more than one DWC Nav.

***

## Offcanvas Mode

Turn on **DWC Nav > Content > Offcanvas > Offcanvas Mode** to use the mobile menu on every screen size. The menu button opens it, also on desktop.

* **Flyout Offcanvas**: on desktop, submenus open as panels beside the side panel instead of inside it.
* **Flyout On Hover**: flyout submenus open on hover instead of click.

***

## Mega menus on mobile

A mega menu shows its content inside the mobile menu. Use Breakdance's breakpoint settings on the content to change its layout on phones, for example one column instead of three.

* **Breakout** (DWC Mega Menu > Content > Mobile Behaviour): the mega menu opens from the header instead of inside the mobile menu.
* For a breakout panel that covers the screen with no back arrow (like a search or bag panel), set its **Submenu Reveal** buttons to **Accordion** and turn on the **Fill Screen** toggle. With **Slide**, the panel already fills the screen and shows a back arrow.
* Items moved into the header get a thin border by default. Change it or turn it off in the **Breakout Items** group (DWC Nav > Design). Set its **Border Style** dropdown to **None** for no border.
* The **Inline Padding** and **Block Padding** fields in DWC Mega Menu > Content > Panel can be set per breakpoint, for example less padding on phones.
* In Offcanvas Mode, the panel is narrow on a large screen too, but Breakdance's breakpoints follow the screen. So build mega menu content that wraps by itself when there isn't room, for example columns in a row that wraps.
