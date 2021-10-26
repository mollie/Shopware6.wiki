
- [Overview](#Overview)
- [Shipping an order](#Shipping-an-order)
  - [1. Administration](#1-administration)
  - [2. Shopware API](#2-shopware-api)


## Overview

Mollie allows you to keep track of your shipments if you also create orders in Mollie.
If you work with payments by Klarna, such as "Pay Later" or "Slice It", shipping is required to get your money from Klarna.


As soon as you have a valid (authorized, paid, ...) order in Mollie, you can start to "ship" your items.
This can be done in the Administration of Shopware.

## Shipping an order

## 1. Administration

To ship an order, open the Administration and navigate to the detail page of your order.
Now simply select the `Delivery Status: Shipped` in the dropdown in Shopware.

Your order should now be automatically marked as shipped in the Mollie Dashboard.
If the payment status was "authorized", it should also switch to "paid" as soon as everything is processed.

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/shipments_admin.png">]()


## 2. Shopware API

You can also use our simple HTTP API endpoints to trigger either a full or a partial shipment.
This is a perfect combination if you have automatic processes or other tools that you want to integrate.

Mollie uses the Shopware 6 API.
This means that the credentials and tokens for the Shopware API are required to trigger these actions.


### Full Shipment
Use this URL and provide the Shopware order number to start a full shipment of all items in your order.

```ruby 
https://my-shop.domain/api/mollie/ship/order?number=(swOrderNumber)
```

### Partial Shipment
Use this URL and provide the Shopware order number as well as the article number that you would like to ship.
If you add a quantity, only that quantity of the article will be shipped.
If you skip the quantity the full position of that article is being shipped.

```ruby 
# Ship the full position of the article
https://my-shop.domain/api/mollie/ship/item?order=(swOrderNumber)&article=(swArticleNumber)

# Ship only 2 items of that article position
https://my-shop.domain/api/mollie/ship/item?order=(swOrderNumber)&article=(swArticleNumber)&quantity=2
```
