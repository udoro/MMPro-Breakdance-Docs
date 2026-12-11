---
icon: wrench
---

# Troubleshooting

## The DWC elements aren't in the Add panel

Your license key isn't active on this site. Go to **Breakdance > Mega Menu Pro** and check the **Status** line. See [License & Updates](license-and-updates.md).

Your live site isn't affected. The menu keeps working for visitors.

***

## A DWC element shows a notice instead of its settings

Same cause: activate your license key in **Breakdance > Mega Menu Pro**, then reload the builder.

***

## I can't drop an element where I want it

The DWC elements only go where they fit. For example, a DWC Nav goes inside a DWC Menu Row, and a DWC Mega Menu goes inside a DWC Nav. See the table in [Building the Header](building-the-header.md#how-the-elements-fit-together).

The DWC Header goes at the top level of a header template, not inside a Section.

***

## Styles look old after an update

The plugin refreshes the CSS of your headers and pages after an update, the next time someone opens wp-admin. If a style still looks old:

1. Go to **Breakdance > Settings > Tools**.
2. Click the button under **Regenerate CSS Cache**.
3. Clear your caching plugin or host cache, if you use one.

***

## A dropdown opens in the builder and won't close

**Keep Open** is on. Turn it off in the DWC Dropdown or DWC Mega Menu, **Content > Builder**. It only affects the builder.

For tabs, it's **Show Content** on the DWC Tab.

***

## Stripe Style, Adaptive Height or Liquid Glass don't show in the builder

They only run on the live site. Open the page in a browser to see them.

***

## The menu doesn't turn into the mobile menu when I expect

Check **DWC Nav > Content > Mobile Menu > Mobile Menu From**. The mobile menu starts at that breakpoint and goes down from there.

***

## A link to `#menu=…` doesn't open anything

* Check the name: it's the item's text in lowercase, with dashes between words. See [Open in Menu](open-in-menu.md#the-menu-items-name).
* If you renamed the menu item, give it a **Menu ID** so the link keeps working.
* Test on the live site, not in the builder.

***

## Still stuck?

Email the address in your Gumroad dashboard. Say which version you use (**Plugins** screen), and send the page link if you can.
