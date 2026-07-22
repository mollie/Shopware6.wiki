<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/billink.png"/>
</p>

Billink is a Buy Now, Pay Later method that lets your customers pay after delivery via
invoice, while you as a merchant are paid upfront. It is available for both B2C and B2B
customers.
[More details](https://www.mollie.com/payments/billink)

> Available since plugin version 5.2.0.

## Configuration

The payment method is integrated like every other payment method in Shopware.
Just activate it, and make sure it's assigned to your Sales Channels.

Please also verify that the payment method is enabled within your Mollie Dashboard.

## Workflow

When a customer starts a checkout with Billink, the plugin sends the order information
(customer + line items) to Mollie for verification. Depending on the risk and identity
check, the payment can be declined.

If the order is approved, the payment first receives the status **authorized**.

**Why "authorized" and not "paid"?**

Billink is a pay-after-delivery method. To receive your money as a merchant, you need to
mark the order as **shipped**. This triggers the capture and transitions the payment to
**paid**.

## Shipping an order

Please see this page for all options on how to ship orders: [Shipments](Shipments)

## What to consider?

Supported Currency: EUR

Available in: NL, BE
