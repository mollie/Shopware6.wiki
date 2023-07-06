If you are using the new Shopware 6.5 please keep in mind that the ZIP file of the plugin supports Shopware 6.4 and 6.5 out of the box.
T his means that Administration artifacts are built using Shopware 6.4 which also works in Shopware 6.5.

Our storefront artifacts are built using a custom webpack implementation that creates a separate **mollie-payments.js** file
that is loaded in the storefront.

If you do not want to use this additional resource (e.g. for agencies), you can revert to the Shopware default behaviour by enabling this in the plugin configuration.

Afterwards please run the Shopware command to rebuild the storefront artifacts.

```ruby 
`bin/build-storefront.sh`
```

## File Overview

### Resources/public/administration/

This file comes with all pre-built administration JS and CSS classes.
They are built on Shopware 6.4 to support both Shopware 6.4 and 6.5.

### Resources/public/static/js/mollie-payments.js

This is our pre-built custom webpack JS for the storefront.
It's used by both Shopware 6.4 and 6.5, by fetching it as additional resource.

### Resources/app/storefront/dist/storefront

This is removed, and that's OK.
We use our custom storefront webpack to build the JS and CSS files.
However, if you want to use the "all.js", you can turn ON the Shopware default Javascript way.

In this case, you need to build your storefront as described above.
This will automatically lead to the creation of files in this folder, which are then further on copied to the public directory of Shopware.

The custom webpack JS file still exists, but is not used anymore in the TWIG storefront.