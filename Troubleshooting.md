Here you can find a list of different problems along with possible solutions.
Let us know, if anything is missing!


- [Payment Methods](#payment-methods)
  - [Payment Method not existing](#payment-method-not-existing)
- [Orders](#Orders)
    - [Order Error Payment Method not enabled](#order-error-payment-method-not-enabled)
    - [Order is refunded but stays paid](#order-is-refunded-but-stays-paid)





  
## Payment Methods

## Payment Method not existing
The current version of the plugin only installs new payment methods if the plugin is reinstalled.
We are improving this, but for now you need to reinstall the plugin.
Please keep in mind, to keep your plugin data when doing this!


## Orders

### Order Error Payment Method not enabled

If orders of a certain payment method do not work at all, it could be that the logs show an error like this

```
The payment method is not enabled in your website profile
```

This means, that the payment method is not enabled in Mollie itself.
So Shopware might be configured correctly, but you also have to login to your Mollie Dashboard and make sure that
the payment method is also enabled there.

Please note, some payment methods need to be verified if you meet the requirements to be able to use them.


### Order is refunded but stays paid

With one of the recent changes in Mollie, the process of a refund takes a bit.
So if you start a refund, it's not automatically refunded and thus appears as "paid" in Shopware.
Once the refund is complete, it will be automatically updated in Shopware using webhook notifications.
You can open the transaction in the Mollie dashboard to see if a refund is in process.
