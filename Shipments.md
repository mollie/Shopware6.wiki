
- [Overview](#Overview)
- [Shipping an order](#Shipping-an-order)
  - [1. Administration](#1-administration)
  - [2. Automatic Shipping](#2-automatic-shipping)
  - [3. Shopware API](#3-shopware-api)
  - [4. Flow Builder](#4-flow-builder)
- [Tracking Information](#Tracking-Information)


## Overview

> ⚠️ **Tracking information is no longer available (since 5.x / Payments API).** With the
> switch to the Mollie Payments API, Mollie no longer supports shipment tracking
> information. Shipments still work, but any tracking data (carrier, code, URL) is no longer
> sent to or shown by Mollie. See [Tracking Information](#tracking-information) below.

Mollie allows you to keep track of your shipments if you also create orders in Mollie.
If you work with payments by Klarna, such as "Pay Later" or "Slice It", shipping is required to get your money from Klarna.


As soon as you have a valid (authorized, paid, ...) order in Mollie, you can start to "ship" your items.
This can be done in the Administration of Shopware.


## Shipping an order

## 1. Administration

To ship an order, open the Administration and navigate to the detail page of your order.
We have prepared the `Mollie Actions` for you, that contain options to ship the order.

> This feature is enabled, as long as the order has not yet been shipped. 


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/mollie-actions.png" width="600px"/>

<hr />

Just click on the `Mollie Actions` shipment or directly on the shipping of a specific `line item`.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/mollie-item-actions.png" width="500px"/>

<hr />

This will bring up a dialog where you can enter the quantity to be shipped, along with additional tracking information.

> You can read more about Tracking Information later on this page.


<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/ship-dialog.png" width="500px"/>

<hr />
You can also batch ship several Products in on order. 
If you click on the "Ship through Mollie" button in the Mollie section of the order.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/batch_shippment_button.png" width="500px"/>

You will see a modal form where you can define which items should be shipped with a specific quantity.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/batch_shipment_dialog.png" width="500px"/>
<hr />

Ship the order, and you should immediately see this information in the Mollie Dashboard.

## 2. Automatic Shipping

If you have configured the "Automatic Shipping" in the plugin configuration, then all you have to do, is to transition the order to be "shipped".
Your shipment in Mollie should automatically be created for you.

> Please note, this will also work for transitions through the API or other parts of your Shopware system.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/shipments_admin.png" width="500px"/>





## 3. Shopware API

You can also use our simple HTTP API endpoints to trigger either a full or a partial shipment.
This is a perfect combination if you have automatic processes or other tools that you want to integrate.

Mollie uses the Shopware 6 API.
This means that the credentials and tokens for the Shopware API are required to trigger these actions.

> **Note (since 5.x):** The `trackingCarrier`, `trackingCode` and `trackingUrl` fields in
> the examples below are still accepted for backwards compatibility, but they no longer
> have any effect, since the Mollie Payments API no longer supports shipment tracking.


### Full Shipment
Use this URL and provide the Shopware order number to start a full shipment of all items in your order.

```ruby
https://my-shop.domain/api/mollie/ship/order
```

The API accepts POST requests with the json payload looking like this:
```json
{
    "orderNumber": "10001",
    "trackingCarrier": "DHL",
    "trackingCode": "123456789",
    "trackingUrl": "https://example.com"
}
```

### Partial Shipment
Use this URL and provide the Shopware order number as well as the article number that you would like to ship.
If you add a quantity, only that quantity of the article will be shipped.
If you skip the quantity the full position of that article is being shipped.

The endpoint is implemented to accept either the product number or the product ID of the article. You can also use Mollie's `odl_` line item IDs.
This helps external systems to easily execute shipments without having to look up additional internal IDs.

1. Ship the full position of the article

```ruby 
https://my-shop.domain/api/mollie/ship/item
```
Example JSON:
```json
{
    "orderNumber": "10001",
    "productNumber": "odl_F6TAp7LR83vaekZvAKjKJ", // or Shopware Product Number
    "trackingCarrier": "DHL",
    "trackingCode": "1",
    "trackingUrl": "https://example.com"
}
```
2. Ship only 2 items of that article position

```ruby
https://my-shop.domain/api/mollie/ship/item
```
Example JSON:
```json
{
    "orderNumber": "10001",
    "productNumber": "SWDEMO10001", // or Mollie line item ID
    "quantity": "1",
    "trackingCarrier": "DHL",
    "trackingCode": "1",
    "trackingUrl": "https://example.com"
}
```


## 4. Flow Builder

The Mollie plugin offers a separate action for the Shopware Flow Builder.
This helps you to trigger full shipments based on trigger events and conditions within the Shopwar eco-system.

You can read more about the Flow Builder here: [Flow Builder Integration](Flow-Builder)

To create a new shipment based on Flow Builder, just use the action "Ship Order (Mollie)".
This configuration window will tell you everything you need to take care off, such as disabling any additional
automations that might interfere with this action.

That's it :)

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/flowbuilder-action.png" width="600px"/>




## Tracking Information

> ⚠️ **No longer available since 5.x (Payments API).** Mollie removed shipment tracking
> from the Payments API, so tracking information is no longer transmitted to Mollie. The
> shipment itself still works. The section below is kept for historical reference and
> applies to older plugin versions using the Orders API.

The Mollie plugin allows you to send additional tracking information to Mollie.

This includes the postal carrier, a tracking number and an optional tracking URL.

Follow this guide to configure a full tracking of your shipments.


### Shopware Shipping Methods
We start by updating our shipping methods in Shopware.
Open the Shopware Settings / Shippings in the administration and edit the details of your existing ones.

Only the name of the entry and the tracking url are important for Mollie.

The name of the shipping method will be used as the "carrier" name in Mollie.

If you also want to provide tracking URLs then simply configure it with Shopware standard.

Here is a template with a carrier URL along with the tracking code of the order, as described by Shopware.
The tracking code is filled with a variable that Shopware offers.
If somehow the URL appears to be invalid or not supported by Mollie, then the URL is not sent to Mollie.
Thus, the worst case should be, that the URL is not sent, but a shipping should always work.

```ruby 
https://www.the-shipping-carrier-domain..../track?code=%s
```

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/tracking-config.png">]()


### Provide Tracking Code
As soon as you have a tracking code for your order, you need to add it to the default fields of Shopware.
This can be done manually, or maybe through an existing plugin that you might have to automate these things.

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/add-codes.png">]()

That's it - we just use the default value of Shopware for the tracking code.


### Ship through Mollie
Once the data is existing and prepared, you can simply start a "shipment" with one of the options above.

The displayed screens should already have everything set up correctly for you.

If you have multiple tracking codes, you can simply click on either of them to load their data.

Don't forget, you can always edit the tracking information before sending it, or even completely disable them again.

<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/ship-with-codes.png" width="600px"/>


Ship the order and you should now immediately see the shipment along with tracking information in the Mollie Dashboard.

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipment/mollie-shipments.png">]()