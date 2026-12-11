---
icon: desktop-arrow-down
---

# Installation & Getting Started

## Before you start

You need **Breakdance** (tested with version 3.0) on a WordPress site, WordPress 6.5 or newer, and PHP 7.4 or newer.

***

## Installation

Do all three steps, in order.

### 1. Install the plugin

1. Download the zip file from your Gumroad library. Don't unzip it.
2. In WordPress, go to **Plugins > Add New Plugin** and click **Upload Plugin**.
3. Choose the zip file, click **Install Now**, then **Activate**.

### 2. Activate your license key

1. Go to **Breakdance > Mega Menu Pro**.
2. Paste your license key into the **License key** field and click **Activate**.

You'll find your key in your Gumroad receipt email and on your download page. Until you activate it, the DWC elements are locked in the builder. See [License & Updates](license-and-updates.md).

### 3. Add the header

1. Go to **Breakdance > Headers** and click **Add Header**.
2. Under the new header in the list, click **Settings**.
3. Give it a **Title**, for example `My Header`.
4. Set **Location** to **Everywhere / Everywhere** to show it on every page, or pick only the pages it should show on. Click **Save**.
5. Under the header in the list, click **Edit in Breakdance**.
6. Click **Add**, open the **Mega Menu Pro** group and add a **DWC Header**.

Add the DWC Header at the top level of the template, not inside a Section. It comes with sample menus, so you can see each kind at once. Change the text and links, and delete what you don't need:

```
DWC Header
└── DWC Menu Row
    ├── DWC Logo
    ├── DWC Nav
    │   ├── DWC Mega Menu       "Products"      link cards and a promo card
    │   ├── DWC Mega Menu       "Solutions"     a DWC Tabbed Nav with three tabs
    │   ├── DWC Dropdown        "Resources"     Blog, Guides, Help center
    │   │   └── DWC Dropdown    "Company"       About, Careers, Contact
    │   ├── DWC Menu Item       "Pricing"       with a "New" badge
    │   └── DWC Menu Item       "Get started"   shown as a button
    └── DWC Mobile Toggle
```

The sample menus are styled with the wireframe classes Mega Menu Pro adds to your site. See [Design Library](design-library.md#design-classes).

7. Save, then open your site. On desktop the menu sits in a row with your logo. On a phone it turns into a menu button that opens the mobile menu.

***

## Next steps

* Add your logo: select the **DWC Logo** and choose an image. See [DWC Logo](elements/logo.md).
* Change the links: select a **DWC Menu Item** and set its **Text** and **Link**.
* Build a mega menu: see [Mega Menus & Dropdowns](mega-menus-and-dropdowns.md), or start from a ready design in the [Design Library](design-library.md).
* Set up the mobile menu: see [Mobile Menu](mobile-menu.md).
* Make the header sticky: see [Sticky & Overlay Header](sticky-and-overlay.md).
