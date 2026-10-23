Since plugin version 5.0 the plugin uses the **native Shopware JavaScript build** for the
Administration and the Storefront. There is no custom webpack build anymore.

Support for Shopware 6.4 was dropped, so the former *Javascript* setting in the plugin configuration
("Use Shopware Default Javascript") has been removed as well (see [Plugin Configuration](Plugin-configuration)).

## How the artifacts are built

The release ZIP is built with the [shopware-cli](https://github.com/shopware/shopware-cli)
(`make release` in the plugin repository). It builds the Administration and Storefront JavaScript
the same way Shopware builds the JavaScript of any other plugin.

If you install the plugin from the ZIP file (Shopware Store or Github Releases), all artifacts
are already included and you don't need to build anything.

If you install the plugin with Composer or from the Github sources, please build the
JavaScript like for every other plugin, e.g. with the Shopware build scripts:

```ruby
bin/build-administration.sh
bin/build-storefront.sh
```

## File Overview

### Resources/public/administration/

This folder contains the pre-built Administration JS and CSS files.

### Resources/app/storefront/dist/storefront/js/

This folder contains the pre-built Storefront JS, which is included in the Shopware storefront
bundle (`theme:compile`) like the JavaScript of every other plugin.

To support all Shopware versions with the same ZIP file, the file exists in two locations:

| File | Used by |
|------|---------|
| `js/mollie-payments/mollie-payments.js` | Shopware 6.6 and 6.7 |
| `js/mollie-payments.js` | Shopware 6.5 |

Both files are identical.

## Before 5.0 (deprecated)

> ⚠️ **Deprecated:** This only applies to plugin versions before 5.0.
>
> To support Shopware 6.4 and 6.5 with the same ZIP file, the Storefront artifacts were built with a
> custom webpack implementation that created a separate `Resources/public/static/js/mollie-payments.js`
> file, which was loaded in the storefront via Twig. With the plugin configuration
> "Use Shopware Default Javascript" you could switch to the Shopware default behaviour (`all.js`).
> Both the custom webpack build and this configuration have been removed in 5.0.
