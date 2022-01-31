
- [Overview](#Overview)
- [Refunding an order](#refunding-an-order)
  - [1. Administration](#1-administration)
  - [2. Shopware API](#2-shopware-api)
  - [3. Flow Builder](#3-flow-builder)
- [Troubleshooting](#troubleshooting)
    - [Refund with Discounts and Promotions](#refund-with-discounts-and-promotions)
    

## Overview

Refunds in Shopware 6 may be done through administration per order. Just open an order that payment status is paid or
partial refunded.

Adding a refund (full or partial) takes up to 2 hours at Mollie. 

In this time you may cancel the refund if you want. 
After that time has passed however, a webhook will be fired which automatically updates the orders in Shopware accordingly.



## Refunding an order


## 1. Administration

To start a new refund with the Administration, just Open the order details in the Shopware Administration.

You can refund the full order by using the `Mollie Actions` button and open the refund for the order.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/mollie-actions.png" width="600px"/>

<hr />

This will open a dialog that helps you to either refund the full amount of the order, or just a partial amount.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/partial_refunds_modal_open.png" width="450px"/>

<hr />

Click on `Refund` and the plugin should automatically start the process.


> Please note, that it may take up to 2 hours until you receive a webhook with the refund payment status. 
> Until that, you can simply cancel any pending refunds.


### Cancel Pending Refunds 

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/partial_refunds_modal_pending_refunds.png" width="600px"/>


Pending refunds may be cancelled by you in the Shopware administration or in the Mollie dashboard.

First click the three dots on the right side of your refund.
A little context menu opening. 

Click on "Cancel this refund" and the refund is cancelled at Mollie.


## 2. Shopware API

You can also use our simple HTTP API endpoints to trigger either a full or a partial refunds.
This is a perfect combination if you have automatic processes or other tools that you want to integrate.

Mollie uses the Shopware 6 API.
This means that the credentials and tokens for the Shopware API are required to trigger these actions.


### Full Refund
Use this URL and provide the Shopware order number to start a full refund of your order.
You can also add a custom description, so you know what this refund was all about.

```ruby 
# Full Refund
https://my-shop.domain/api/mollie/refund/order?number=(swOrderNumber)

# Full Refund with custom description
https://my-shop.domain/api/mollie/refund/order?number=(swOrderNumber)&description=(description)
```

### Partial Refund
Use this URL and provide the Shopware order number as well as a custom amount for the partial refund.
The custom description parameter is also available here.

```ruby 
# Partial Refund
https://my-shop.domain/api/mollie/refund/order?number=(swOrderNumber)&amount=(amount)

# Partial Refund with custom description
https://my-shop.domain/api/mollie/refund/order?number=(swOrderNumber)&amount=(amount)&description=(description)
```


## 3. Flow Builder

The Mollie plugin offers a separate action for the Shopware Flow Builder.
This helps you to trigger full refunds based on trigger events and conditions within the Shopwar eco-system.

You can read more about the Flow Builder here: [Flow Builder Integration](Flow-Builder)

To create a new refund based on Flow Builder, just use the action "Refund Order (Mollie)".
This configuration window will tell you everything you need to take care off, such as disabling any additional
automations that might interfere with this action.

That's it :)

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/flowbuilder-action.png" width="600px"/>




# Troubleshooting

## Refund with Discounts and Promotions
Shopware creates a separate line item for cart discounts. 

This means that your discount will not be considered if you do a partial refund only on a single product line item.

The amount to be refunded does also somehow depend on what you, as a merchant, prefer in that situation. So let's imagine "buy 3 same t-shirts and get 1 FREE". The customer then returns 1 item - what would you refund - 1 full price, 1/3rd price or NOTHING?

The only solution is to do a refund with a custom amount that you, as a merchant, can approve and use.

This can be done in the order view within the Shopware Administration or directly in the Mollie Dashboard.
