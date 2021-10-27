Here you can find a list of different problems along with possible solutions.
Let us know, if anything is missing!


- [Payment Methods](#payment-methods)
  - [Payment Method not existing](#payment-method-not-existing)
- [Orders](#Orders)
    - [Order is refunded but stays paid](#Order-is-refunded-but-stays-paid)

  
## Payment Methods

## Payment Method not existing
The current version of the plugin only installs new payment methods if the plugin is reinstalled.
We are improving this, but for now you need to reinstall the plugin.
Please keep in mind, to keep your plugin data when doing this!


## Orders

### Order is refunded but stays paid

With one of the recent changes in Mollie, the process of a refund takes a bit.
So if you start a refund, it's not automatically refunded and thus appears as "paid" in Shopware.
Once the refund is complete, it will be automatically updated in Shopware using webhook notifications.
You can open the transaction in the Mollie dashboard to see if a refund is in process.
