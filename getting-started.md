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

1. Go to **Settings > Mega Menu Pro**.
2. Paste your license key into the **License key** field and click **Activate**.

You'll find your key in your Gumroad receipt email and on your download page. Until you activate it, the DWC elements are locked in the builder. See [License & Updates](license-and-updates.md).

### 3. Add the header

1. Go to **Breakdance > Headers** and click **Add Header**.
2. Choose where the header shows. **Everywhere** puts it on every page. The **Applies To** column of the Headers list shows what you picked.
3. Open the header in the Breakdance builder.
4. Click **Add**, open the **Mega Menu Pro** group and add a **DWC Header**.

Add the DWC Header at the top level of the template, not inside a Section. It comes ready to use:

```
DWC Header
└── DWC Menu Row
    ├── DWC Logo
    ├── DWC Nav
    │   ├── DWC Menu Item       "Home"
    │   ├── DWC Dropdown        "Services"
    │   │   ├── DWC Menu Item
    │   │   └── DWC Menu Item
    │   ├── DWC Mega Menu       "Mega Menu"
    │   └── DWC Menu Item       "Contact"
    └── DWC Mobile Toggle
```

5. Save, then open your site. On desktop the menu sits in a row with your logo. On a phone it turns into a menu button that opens the mobile menu.

***

## Next steps

* Add your logo: select the **DWC Logo** and choose an image. See [DWC Logo](elements/logo.md).
* Change the links: select a **DWC Menu Item** and set its **Text** and **Link**.
* Build a mega menu: see [Mega Menus & Dropdowns](mega-menus-and-dropdowns.md).
* Set up the mobile menu: see [Mobile Menu](mobile-menu.md).
* Make the header sticky: see [Sticky & Overlay Header](sticky-and-overlay.md).
