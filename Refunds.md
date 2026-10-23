- [Overview](#overview)
- [1. Refund Manager](#1-refund-manager)
    * [Starting Refunds](#starting-refunds)
        + [Full Refund](#full-refund)
        + [Refund Partial Amount](#refund-partial-amount)
        + [Refund with Items/Stock](#refund-with-items-stock)
        + [Refund with Promotions](#refund-with-promotions)
    * [Managing Refunds](#managing-refunds)
    * [Flow Builder Support](#flow-builder-support)
    * [Stock Reset](#stock-reset)
        + [3rd Party Integration](#3rd-party-integration)
    * [Additional Features](#additional-features)
        + [Focus Color in Editing Matrix](#focus-color-in-editing-matrix)
        + [Rounding Checks](#rounding-checks)
- [2. Shopware API](#2-shopware-api)
    * [Get Refund Data](#get-refund-data)
    * [Start Refund](#start-refund)
    * [Cancel Refund](#cancel-refund)
    * [Removed endpoints](#removed-endpoints)
- [3. Flow Builder](#3-flow-builder)
- [4. Shopware Return Management ](#4-shopware-return-management)

## Overview

Mollie has different options to handle refunds.
You can use the Administration, the Mollie Dashboard, Flow Builder Events or the Shopware API.

This page explains all available options.

Please keep in mind, when starting a refund in Mollie, it takes about 2 hours before its confirmed.
Until then, you can still cancel a pending refund.
The order itself is still "paid" in that period.

## 1. Refund Manager

Since version 2.2, the plugin contains a full Refund Manager.
When we talk about the "Refund Manager", we talk about 2 things.

While the actual Refund Manager is a module within the Shopware Administration, it is also
a core concept and service inside the plugin, that is also used by the Flow Builder and when refunding using the plugin API.

The basic idea is, to offer a simple API with meaningful data, that leads to a full refund workflow.
It contains the financial refund through Mollie, an optional reset of the available product stock, and also the start of Flow Builder events.
To offer everyone a good experience right from within Shopware, we've created the matching Administration module,
which can be used, but is not the only way for the refund process.

> If you have any ideas, we would love to hear them.
> We're always more than happy to improve our services for you.


<hr />


The Refund Manager can be found in the `Mollie` section within the order in the Shopware Administration.

> **Since 5.x:** The Mollie actions (refunds, shipments, ...) now live in a dedicated
> **Mollie tab** in the order detail view. In earlier versions they were shown directly
> when opening an order.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/mollie-tab.png" width="600px"/>



This will open a modal with the full Refund Manager.

<hr />

The Refund Manager consists of 3 areas.

At the top it shows you all line items and deliveries of your cart inside our "Editing Matrix" that can be used to prepare a refund.
Below you see a list of all existing refunds. These refunds will be fetched directly from the Mollie Dashboard.
This means that it does not only show refunds made inside Shopware, but also refunds that have been created in the Mollie Dashboard.
The bottom area contains all kinds of instructions along with the actual working area to start and finish a refund.

Let's start with a few refunds.



<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-manager-areas.png"/>


<hr />

### Starting Refunds

#### Full Refund

If you just want to refund the full order, then we have a separate button for this.
This will collect all items and mark every item as refunded in Mollie.

> Please keep in mind, it will not reset the stock.
> Resetting the stock needs explicit information provided by you (described later).

With this refund, and with all other refunds, you can also provide a custom bank/card statement description as well as an internal description,
which will be used for the refund.

After your refund has been created, it will be displayed as PENDING in the list below.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-full.png"/>

#### Refund Partial Amount

If you only want to refund a custom amount, then simply enter any valid amount in the corresponding field.
You can also add a description for your refund.

Once ready and verified, simply click on the refund button to start your custom refund.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-partial.png"/>

#### Refund with Items/Stock

If you need more than just a simple amount refund, then our Refund Manager allows you to also specify the quantity to be refunded.
This helps you to identify what has already been refunded, and for what price it has been refunded.

This is the first time that we use our editing matrix.

The editing matrix shows you all line items and deliveries of the order.
Just define the number of items you want to refund, as well as their price for the refund.
You have the freedom to decide what you want to do. You can refund the original amount, or just a different amount for the item.
Or you can decide to refund a quantity, or a mixture of both.
All these preparations will then be aggregated to a final refund amount in our text field in the working area.
This final refund amount, can also be adjusted again.

Using the editing matrix does also give you the option to reset the stock.
Whenever you enter a quantity to be refunded, the reset-stock field is also filled in automatically (can be turned off in plugin configuration).
This quantity is always the suggestion, so you can indeed adjust it to your needs.
E.g. if your customer sends back 2 pieces of your product, but only 1 can be sold again, then just refund 2 pieces, and only use 1 piece for the stock reset.



<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-items.png"/>

#### Refund with Promotions

Promotions in Shopware 6 are implemented as separate line items.
This is also the way how they will be sent to Mollie.

If we have 2 products and 1 promotion, this means we have 3 separate line items in Shopware and Mollie.

When you want to refund all products that have been discounted, simply refund all products along with the full promotion line.
This will lead to a final sum, that should match the expected amount to be refunded.

But what if you only want to refund a subset of the products that have been affected by a promotion?
In this case, you always need to think about what should be done.

The complexity and endless possibilities of promotions and rules in Shopware does not allow us to "rebuild" why a product has been discounted.
But also besides this, what would you refund if you have something like "Buy 2 get 1 for free", and the customer returns 1 item? Would
you refund the full price? A discounted one? Nothing? That answer differs from merchant to merchant.

What the plugin can offer you is, that we read the composition of the promotion line item. This contains all products that have been discounted
along with their quantity and price. That result has been added to the "Deduct Promotion" checkbox feature.
Every product that has been discounted with a promotion, gives you the option to deduct the promotion value of that item directly within that line.
When you use this, you do not have to refund the promotion line item itself, because the product price is already the reduced one.

> This is a convenient way, but please always verify what you are doing!

Once your editing matrix is prepared, simply check your final refund amount, add an optional description and start the refund.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-promotions.png"/>

### Managing Refunds

The existing refunds are visible in the bottom list of the Refund Manager.
You can see the status of the refund (pending, refunded, ...), the description as well as the composition.

The composition gives you detailed information about what has been refunded with that entry.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-composition.png"/>



> Please keep in mind, not all types of refunds show you a composition.
> If you have created refunds without item information, like an amount-only refund, then
> no information about the items are available.


If you want to cancel a pending refund, just use the button for it inside the context menu of the item.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/refund-cancel.png"/>

### Flow Builder Support

The refund process, if processed by Mollie, takes around 2 hours. Until then, the refund is still "pending".
This means the only way to know that a refund is correctly done, is to hook into the webhooks that tell Shopware
that the status is either "refunded" or "partially refunded".

Flow Builder allows you to use triggers for these Webhook payment status updates.

If you however want to immediately trigger something as soon as the refund has been started, then there's another
Flow Builder trigger available which has the name "Mollie > Refund > Started".

This will be immediately fired when the Refund Manager refund has been called.
This will also be called from the API or from the Flow Builder "Refund Action".


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/flowbuilder-refund-started.png" width="600px"/>

### Stock Reset

The Refund Manager has a built-in stock management which automatically increases the available stock
for a product, if requested.
The default implementation is working like the Shopware one, and increases the values based on SQL statements.

#### 3rd Party Integration

If you are a plugin or partner who is in charge of handling the stock for the shop, then Mollie offers you an easy
to use `StockManagementInterface`.
You can simply decorate the original Mollie stock manager, and replace it with your custom logic.
The interface is designed to give you everything you need to identify the item and create your own behaviour and conditions for a stock update.

Mollie will call the stock manager only as final step if the refund process worked without an error.

### Additional Features

#### Focus Color in Editing Matrix

You might recognize a yellow background color appearing in your text fields within the editing matrix.
This is the "Focus Color".
When you start with your first input in a line, that field is highlighted, because your focus was on that.
The color helps you when you have a longer list and want to see what items are refunded based on a quantity
and what items might be refunded because you are refunding "money".

The focus color can be reset by either resetting the whole form, or a single line in the context menu of a line.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/focus-color.png" width="600px"/>

#### Rounding Checks

With all the combinations, it can just happen that rounding errors occur.
This could however mean, that the refund amount is e.g. off by 1 cent. And you probably don't want to forget a single cent right?
If the difference to the remaining amount is 5 cent, then a "fix" button will be visible.
This one tells you that there is a slight difference, and allows you to easily adjust the amount.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/fix-diff-btn.png" width="600px"/>

## 2. Shopware API

You can also use our HTTP API endpoints to start refunds.
This is a perfect combination if you have automatic processes or other tools that you want to integrate.

Mollie uses the Shopware 6 Admin API.
This means that the credentials and tokens for the Shopware API are required to trigger these actions.
All endpoints require the Shopware order ID (not the order number).
These are the same endpoints that are used by the Refund Manager in the Administration.

> *(since 5.7.0)* Creating and cancelling refunds through the API requires the matching
> Refund Manager permission (CREATE / DELETE) in the role of the user or integration.
> See [Admin Permissions](Admin-Permissions).

#### Get Refund Data

Returns the current refund data of an order: the totals (remaining, refunded, pending refunds,
voucher amount, rounding difference), the line items with their already refunded quantities
and amounts, and the list of refunds at Mollie.

```ruby
POST /api/_action/mollie/order/refund-overview
```

```json
{
   "orderId" : "sw-order-id-123"
}
```

#### Start Refund

Starts a full or partial refund, optionally with line items and stock reset.

```ruby
POST /api/_action/mollie/refund
```

```json
{
   "orderId" : "sw-order-id-123",
   "amount": 15,
   "description": "Refund for damaged item",
   "internalDescription": "Ticket #4711",
   "items" : [
      {
        "id" : "sw-order-item-id-123",
        "quantity": 3,
        "amount" : 5,
        "resetStock": 2
      }
   ]
}
```

The JSON above is the full representation.
Please keep in mind there are different options you have.

* If you skip the amount and the items, then a full refund will be created for the order.
* If you provide an amount, but no items, then a refund based only on a custom amount will be done without any items.
* `description` is sent to Mollie, `internalDescription` is only stored in Shopware.

#### Cancel Refund

Cancels a pending refund at Mollie. A credit note that was created for this refund is cancelled as well.

```ruby
POST /api/_action/mollie/refund/cancel
```

```json
{
   "orderId" : "sw-order-id-123",
   "refundId" : "re_xxx"
}
```

#### Removed endpoints

> **Removed in 5.0:** The following endpoints do no longer exist.
> Please use the endpoints above instead.
>
> | Endpoint | Replacement |
> |----------|-------------|
> | `/api/mollie/refund/order?number=(swOrderNumber)&amount=(amount)&description=(description)` (refund by order number) | `POST /api/_action/mollie/refund` with the Shopware order ID |
> | `POST /api/_action/mollie/refund-manager/data` | `POST /api/_action/mollie/order/refund-overview` |

## 3. Flow Builder

The Mollie plugin offers a separate action for the Shopware Flow Builder.
This helps you to trigger full refunds based on trigger events and conditions within the Shopwar eco-system.

You can read more about the Flow Builder here: [Flow Builder Integration](Flow-Builder)

To create a new refund based on Flow Builder, just use the action "Refund Order (Mollie)".
This configuration window will tell you everything you need to take care off, such as disabling any additional
automations that might interfere with this action.

That's it :)

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/flowbuilder-action.png" width="600px"/>

## 4. Shopware Return Management

The Mollie plugin is compatible with the official Shopware Return Management of the Commercial plugin.
However, because of limitations when it comes to flexibility, we recommend using the Mollie Refund Manager instead.

Start by opening an order in the Shopware Administration.
Select the items you want to return and then click on "Return products".

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/commercial-select-items.png" width="600px"/>

Now fill in the form and create a new return.
Once this is done, you still have the option to adjust your items.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/refund/commercial-return.png" width="600px"/>

When you are ready, set the status to "Done". This will trigger a refund in Mollie.
You should be able to see it immediately either in the Mollie Dashboard or in the Mollie Refund Manager from within your
Shopware Administration.

Don't forget, you can cancel pending refunds within 2 hours.
This is also automated, so if you change the status of the return to "cancelled" this will also trigger a cancellation inside Mollie.
However, we recommend reviewing the pending refund in the Mollie Dashboard or within the Mollie Refund Manager in the Administration.

> *(since 5.5.0)* For partial refunds, the amount that you set in the Shopware Return Management
> is refunded at Mollie.

### Disable the Return Management integration

*(since 5.5.0)* If you use the Shopware Return Management only for your return processes, but don't
want it to trigger refunds at Mollie, enable the option **"Disable Return Management integration"**
in the Refund Manager section of the [Plugin Configuration](Plugin-configuration#Refund-Manager).

If enabled, Mollie no longer creates or cancels a refund when a return is processed in the
Shopware Return Management. Refunds then have to be created manually in the Mollie Refund Manager.