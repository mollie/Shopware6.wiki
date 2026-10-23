There are many things you can configure in this plugin.
Here is a description about every single configuration option.
The sections below follow the order of the plugin configuration in the Administration.

- [API](#API)
- [Logger](#Logger)
- [Payments](#Payments)
- [Authorization and capture](#Authorization-and-capture)
- [Credit card](#Credit-card)
- [Apple Pay](#Apple-Pay)
- [Order Management](#Order-Management)
- [Refund Manager](#Refund-Manager)
- [Order State Automation](#Order-State-Automation)
- [Subscriptions](#subscriptions)
- [Rounding](#Rounding)

### API

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/api.png" width="700px"/>

Please configure these settings to make sure the
communication from and to Mollie works correctly.

| Configuration  | Default | Description                                                                                                                                                                                                                                                         |
|----------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Live Key       | -       | This is the API key that is used when in production mode (testing mode disabled). You need this is you are in production mode, and also if you want to test Apple Pay Direct. You can use separate keys for each sales channel if you'd like to.                    |
| Test Key       | -       | This is the API key that is used when testing mode is enabled. You need this if you are in testing mode.                                                                                                                                                            |
| Test Mode      | ON      | This enables or disables the testing mode. If enabled, all payments will show (Mollie Test Mode) in your shop and will be done with the Mollie sandbox/testing environment. If disabled your plugin is in production mode and real payments will be done.           |

You can also test your API keys with the provided button.

### Logger

The general Mollie logs are stored in `var/log` with the prefix `mollie_`.
**Since 5.0** every order also has its own log file in `var/log/mollie/order-<ordernumber>.log`,
which contains all log entries of this order. This makes it easy to provide the logs of a single
order to the Mollie support.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/logger.png" width="700px"/>

| Configuration                         | Default | Description                                                                                                                                                                                                                                                                                       |
|---------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Debug Mode                            | OFF     | Whenever you run into some issue and need to provide more data to Mollie's support, the debug mode can help you gather that data. When enabled, every important step in the Mollie process is being logged in the Mollie log file in the Shopware log directory.                                  |
| Keep log files (days)                 | 14      | Define how many days the general Mollie logs should be saved until they are deleted.                                                                                                                                                                                                              |
| Keep logs of successful orders (days) | 7       | *(since 5.x)* Order-related log entries are stored in a dedicated `mollie` directory (files named `order-<orderNumber>`). This is the retention period for logs of successful (paid or authorized) orders before they are automatically deleted.                                                   |
| Keep logs of failed orders (days)     | 30      | *(since 5.x)* Retention period for order-related logs of failed, cancelled or expired orders before they are automatically deleted.                                                                                                                                                              |

> **Developers:** *(since 5.4.0)* The minimum log level of the Mollie log handlers can be
> configured with the container parameter `mollie.logger.level`. If the debug mode is
> enabled, it overrides this parameter and always logs on debug level.

### Payments

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/payments.png" width="700px"/>

| Configuration                                                   | Default | Description                                                                                                                                                                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Shopware standard behaviour for failed payments             | ON      | If enabled, the default Shopware behaviour is done on failed payments. If disabled, Mollie will guide the user to the Mollie payment page for an easy selection of another payment method to retry the payment.                                                                                                                                                                               |
| Create customers at Mollie                                      | OFF     | If enabled, the plugin will automatically create customers in your Mollie Dashboard and link the orders and transactions to these customers.                                                                                                                                                                                                                                                  |
| Allow payment method selection for payment links                | OFF     | *(since 5.3.0)* If enabled, a customer opening a [payment link](Payment-Links) can choose the payment method themselves. Only the methods that would also be available in the normal checkout are offered (not every Mollie method). If disabled, only the payment method of the order is offered.                                                                                          |
| Use Mollie's availability rules for payment methods             | OFF     | If enabled, the plugin will automatically hide payment methods that are not active for you profile, available for the current cart total amount, not available for the shop currency or not available for the country. Please see this page for about the limits of Mollie: https://help.mollie.com/hc/en-us/articles/115000667365-What-is-the-minimum-and-maximum-amount-per-payment-method- |
| Custom format for Mollie order numbers (Dashboard, PayPal, ...) | -       | You have the option to set a custom format for the orders being generated in Mollie. You can use any text in here (prefix, suffix, ...). To add the dynamic order number, please use {ordernumber} or {customernumber} as placeholder. This means you could create custom prefixes for e.g. test environments by just using "TEST-{ordernumber}", ... The format is also passed on to PayPal as invoice number. |

This section does also contain a button to "Update payment methods".
This will make sure that all payment methods are correctly installed in your system.
In most cases, you do not need this button, because it should all work out of the box.

### Authorization and capture

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/authorization-and-capture.png" width="700px"/>

*(since 5.6.0)*

Mollie either collects the money right at the checkout (**direct payment**) or only places
a **hold** on it. With a hold, the amount is reserved on your customer's account and is
collected when you mark the order as shipped, or released again if you cannot fulfil the
order. That lowers the risk of chargebacks and saves you refunding orders you cannot deliver.

Direct payment is configured per payment method, and like all other options it can be set
per sales channel. If you switch it off for a method, Mollie places a hold instead and the
order stays *authorized* until you mark it as shipped (see [Shipments](Shipments)).
If you switch it on, the *authorized* status is skipped and the order is paid right at the
purchase.

| Configuration | Default | Description                                                                 |
|---------------|---------|-----------------------------------------------------------------------------|
| Billie        | OFF     | Direct payment for Billie. If disabled, the payment is only authorized.     |
| Card          | ON      | Direct payment for credit cards. If disabled, the payment is only authorized. |
| Klarna        | OFF     | Direct payment for Klarna. If disabled, the payment is only authorized.     |
| MobilePay     | ON      | Direct payment for MobilePay. If disabled, the payment is only authorized.  |
| Vipps         | ON      | Direct payment for Vipps. If disabled, the payment is only authorized.      |

More information: [Place a hold for a payment](https://docs.mollie.com/docs/place-a-hold-for-a-payment)

### Credit card

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/credit-card.png" width="700px"/>

| Configuration                          | Default | Description                                                                                                                                                                                                                                                                                 |
|----------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enable Credit Card Components          | ON      | Here you can enable Mollie's credit card components, which enables a form in the checkout where a customer can fill out it's credit card details right in the checkout process. If disabled, Mollie shows the form on the Mollie payment page. Read more about the credit card components here: https://docs.mollie.com/guides/mollie-components/overview |
| Enable One-Click Payments              | OFF     | Allow customers to store their credit cards for repeating orders. Customers can then see previously stored cards during the checkout and in their account. Sensitive data is only stored on the Mollie servers and not in Shopware. This requires Credit Card Components to be enabled. See [One-Click Payments](OneClick-Payments). |
| Enable One-Click Payments compact view | OFF     | Saved cards during the checkout are visualized as real cards. If you don't want this, you can just enable the compact view, to show saved cards as simple lists.                                                                                                                           |

### Apple Pay

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/apple-pay.png" width="700px"/>

| Configuration                        | Default | Description                                                                                                                                                                                                                                      |
|--------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enable Apple Pay Direct              | OFF     | If Apple Pay is active in your shop, you can also enable this integration to show Apple Pay buttons directly within your shop for a smooth checkout experience. This requires the payment method Apple Pay to be assigned to your sales channel. When you enable this option and save the configuration, the Apple Pay domain verification file is downloaded automatically *(since 5.0, before it was downloaded on every plugin installation and update)*. See [Apple Pay Direct](Apple-Pay-Direct#domain-verification-file). |
| Apple Pay Display Restrictions       | -       | Hide the Apple Pay Direct buttons on these pages: category pages, product pages, offcanvas cart and cart page. All without coding, just with a simple configuration.                                                                             |
| Allowed Domains for Apple Pay Direct | -       | Enter the domains that are allowed for Apple Pay Direct, separated by commas. This setting is optional and only required if you are using a headless setup and want to provide an alternative domain for your Apple Pay Direct integration. |

### Order Management

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/order-management.png" width="700px"/>

| Configuration                         | Default | Description                                                                                                                                                                                                                                                  |
|---------------------------------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Bank Transfer Due Date (Days)         | -       | Here you can provide your custom due date in days for bank transfers. This due date is sent to Mollie. Mollie will automatically expire a bank transfer payment after the configured amount of days has passed.                                              |
| Order Lifetime Days                   | -       | Here you can provide your custom lifetime in days for orders. This is sent to Mollie, and Mollie will automatically expire the payment after the configured amount of days has passed. This applies to all payment methods. The lifetime can not be higher than 100 days. Klarna can not be used if the lifetime is more than 28 days, unless another maximum is agreed between you and Klarna. |
| Automatic Shipping                    | ON      | If enabled, the plugin will automatically trigger a shipment at Mollie when the delivery status transitions to 'shipped'. This is only done for orders that were paid with Mollie and for payment methods that support shipments. See [Shipments](Shipments). |
| Automatic Cancellation                | ON      | If enabled, the plugin will automatically cancel Mollie payments when the order is cancelled in Shopware. Only payments that are created, authorized or partially shipped will be cancelled. If partially shipped, only items that where not shipped will be cancelled. |
| Synchronise open payments with Mollie | OFF     | *(since 5.5.0)* If enabled, the plugin regularly checks open payments against the Mollie API and updates their status. This is only needed as a fallback if webhooks can not reach your shop, because it consumes additional resources. Can be enabled per sales channel. See [Webhooks](Webhooks). |

### Refund Manager

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/refund-manager.png" width="700px"/>

| Configuration                         | Default | Description                                                                                                                                                                                                                                                                      |
|---------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enable Refund Manager                 | ON      | Enable or disable the Refund Manager in the Administration. Disable to avoid employees using it, if an external system is responsible for your refund processes.                                                                                                                 |
| Automatically include Stock-Reset     | ON      | If enabled, the quantity for the stock-reset is automatically filled in as soon as you enter something in the "quantity to refund" field.                                                                                                                                        |
| Verify Refunds                        | ON      | If enabled, a verification checkbox needs to be confirmed before you can start the refund. We recommend this to avoid accidental refunds or stock resets.                                                                                                                        |
| Show Instructions                     | ON      | Shows the instructions in the Refund Manager. You can turn these off, once you are familiar with all the features.                                                                                                                                                               |
| Create Credit Notes                   | OFF     | Automatically create a credit note in Shopware when a refund is processed.                                                                                                                                                                                                       |
| Credit Note Prefix                    | Refund: | Prefix added to the label of a copied line item in the credit note. The original line item remains unchanged.                                                                                                                                                                    |
| Credit Note Suffix                    | (empty) | Suffix added to the label of a copied line item in the credit note. The original line item remains unchanged.                                                                                                                                                                    |
| Disable Return Management integration | OFF     | *(since 5.5.0)* If enabled, Mollie no longer creates or cancels a refund when a return is processed in the Shopware Return Management. Refunds then have to be created manually in the Mollie Refund Manager. See [Refunds](Refunds#4-shopware-return-management).                |

### Order State Automation

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/order-state-automation.png" width="700px"/>

Each option defines which order status is set when the payment transitions to the
corresponding payment status. Available values: *Skip this status*, *Open*, *In progress*,
*Completed*, *Cancelled*. See [Order State Automation](Order-state-automation).

This feature is meant for a simple mapping of a payment status to an order status.
For more complex workflows, please use the Shopware [Flow Builder](Flow-Builder).

| Configuration                                 | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                          |
|-----------------------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Order state with a paid transaction           | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a failed transaction         | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a cancelled transaction      | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a authorized transaction     | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a charged back transaction   | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a refund transaction         | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Order state with a partial refund transaction | -       | Defines what order status is used when transitioning to this payment status.                                                                                                                                                                                                                                                                                                                                         |
| Final order state                             | -       | Lock an existing order status as "final" status to avoid additional transitions. Only Refunds and Chargebacks will lead to transitions then. This is useful if you use logistics plugins that might set an order to "done" and then trigger a shipment in Mollie, which would lead to an update with the payment status "paid" from Mollie. This might then reopen the order which can be avoided with this feature. |

### Subscriptions

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/subscriptions.png" width="700px"/>

See [Subscriptions](Subscription).

| Configuration                                                                    | Default            | Description                                                                                                                                                                                                                                                                                                                       |
|----------------------------------------------------------------------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enable Mollie subscriptions                                                      | ON                 | Enables or disables the full subscription functionality. You can turn this off if you don't sell any subscription products. This will also hide the subscriptions in the Administration. Please reload the Administration after changing this setting.                                                                           |
| Show subscription indicator                                                      | ON                 | Shows a subscription indicator on the product detail page of a subscription product.                                                                                                                                                                                                                                              |
| Allow customers to edit billing and shipping addresses for running subscriptions | OFF                | If enabled, customers are allowed to edit their billing and shipping addresses in the shop. Please consider that no new shipping costs will be calculated for modified addresses. Countries are not allowed to be edited.                                                                                                         |
| Allow customers to pause and resume running subscriptions                        | OFF                | If enabled, customers are allowed to pause and resume running subscriptions. This also affects the availability of these features in the administration.                                                                                                                                                                         |
| Allow customers to skip an upcoming subscription renewal                         | OFF                | If enabled, customers are allowed to skip an upcoming renewal of a running subscription. The latest notice period is taken into account. This also affects the availability of these features in the administration.                                                                                                             |
| Allow customers to reorder the subscription product                              | ON                 | If enabled, customers can reorder the product of a subscription from their account. The original product is added to the cart again.                                                                                                                                                                                             |
| Allow customers to change the payment method of a running subscription           | ON                 | If enabled, customers can update the payment method (mandate) used for an active subscription in their account.                                                                                                                                                                                                                  |
| Skip subscription renewal if payment fails                                       | OFF                | If skipped, the plugin will not create new orders on subscription renewals, if the payment was not successful. If not skipped, then a new order is created and the customer can pay again within Shopware.                                                                                                                       |
| Reminder period before renewal (days)                                            | 2                  | Set the days in prior to the renewal for sending renewal reminder events in the system (Flow Builder, Business Events, ...).                                                                                                                                                                                                     |
| Latest notice period before renewal (days)                                       | 0                  | Set a notice period for customers before renewing the subscription. If a subscription renews on Friday and you use "2", then it can be cancelled or paused with latest Wednesday. Use "0" to always allow cancellations.                                                                                                         |
| Behaviour when a subscription product price changes                              | Keep current price | *(since 5.x)* Defines what happens to running subscriptions when the price of the subscription product changes. **Keep current price**: running subscriptions keep their original price. **Notify customer and migrate after notice period**: customers are notified, can cancel within the notice period below, and the new price is applied afterwards. |
| Notice period before price update takes effect (days)                            | 0                  | *(since 5.x)* Only used with "Notify customer and migrate". Number of days between notifying the customer and applying the new price to a running subscription.                                                                                                                                                                  |

### Rounding

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/plugin-configuration/rounding.png" width="700px"/>

See [Rounding](Rounding).

| Configuration                        | Default | Description                                                                                                                                                                                          |
|--------------------------------------|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Create line item in Mollie Dashboard | OFF     | Create a custom line item in Mollie that contains the diff-value. Use this only in case of special setups with special roundings, multiple decimals in products or problems with rounding intervals. |
| Line item name (optional)            | -       | Set a custom name for your separate line item. This helps if you need to identify it in another system.                                                                                              |
| Line item SKU (optional)             | -       | Set a custom SKU for your separate line item. This helps if you need to identify it in another system.                                                                                               |

> **Removed in 5.0:** The former *Javascript* configuration (*"Use Shopware Default Javascript"*)
> has been removed. It existed to support Shopware 6.4, where the plugin compiled the
> storefront JavaScript itself via webpack and linked it in the Twig template, with the
> option to instead let Shopware bundle it natively. Since Shopware 6.4 support was dropped,
> the plugin always uses the native Shopware storefront JavaScript, so this option is no
> longer needed.
