
<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/home-logo.png" />
</p>

Welcome to the Wiki page of the Shopware 6 plugin for Mollie.

This is the central starting point to find all the information you need about the plugin.
Whether you are just starting out as a merchant, agency, tester or developer, or if you need advanced information about specific features, configurations or development setups.

Please use the sidebar to navigate through the documentation.

## Requirements

| Requirement | Minimum version |
|-------------|-----------------|
| PHP         | 8.2             |
| Shopware    | 6.5.8.x         |

> **Since 5.x:** The plugin uses the Mollie **Payments API** (previously the Orders API).
> New orders therefore no longer appear under **Orders** in the Mollie Dashboard. Instead, every
> Shopware transaction is linked to a **payment** in Mollie, which you find under **Payments**
> (see [Troubleshooting](Troubleshooting#16-orders-no-longer-visible-in-the-mollie-dashboard)).
> As a result, some behaviour, routes and developer events have changed. If you are
> upgrading from a 4.x version, please review the [changelog](https://github.com/mollie/Shopware6/releases)
> and the updated pages in this Wiki.

Are we missing something here? Or did you find anything outdated?
Let us know by creating an issue on Github.

Your Mollie Shopware Team