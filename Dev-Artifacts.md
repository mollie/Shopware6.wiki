If you are using the new Shopware 6.5 please keep in mind that the ZIP file of the plugin supports Shopware 6.4 and 6.5 out of the box.
T
his means that Administration artifacts are built using Shopware 6.4 which also works in Shopware 6.5.

Our storefront artifacts are built using a custom webpack implementation that creates a separate **mollie-payments.js** file
that is loaded in the storefront.

If you do not want to use this additional resource (e.g. for agencies), you can revert to the Shopware default behaviour by enabling this in the plugin configuration.

Afterwards please run the Shopare command to rebuild the storefront artifacts.

```ruby 
`bin/build-storefront.sh`
```

