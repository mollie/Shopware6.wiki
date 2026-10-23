<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/klarnasliceit.png"/>
</p>

> Attention, this payment method has been deprecated and is now available inside Klarna ONE!
> Since 5.x this payment method is no longer part of the plugin. Please use [Klarna](Klarna-One) instead.

Klarna is a flexible payment solution, which allows your customers various, flexible, ways to pay. With Mollie you can integrate Klarna: Slice it quickly and start processing payments right away. You only pay for successful transactions, no hidden fees involved.

## Configuration

Slice It is integrated like every other payment method in Shopware. 
Just activate it, and make sure it's assigned to your Sales Channels.

Please also verify that the payment method is enabled within your Mollie Dashboard.

## Workflow

When a user starts a checkout with Klarna, the Mollie Plugin will send the whole order information (customer + line items) to Klarna for further verification.

This means, there is a chance, that Klarna declines the customer due to some risk and identity checks!

If the customer and order is approved by Klarna, your Shopware shop will get the status "authorized" for the payment.

**So why "authorized" and not "paid"?**

Klarna works a bit different.

It starts with "authorized".

To get the money as a merchant from Klarna, you need to mark your order as "shipped". This will trigger the rest of the payment workflow which includes the transitioning to "paid" and that you get your money.

## What to consider?

You need to "ship" authorized orders in order to get the money from Klarna. Also, please keep in mind, that Slice It requires a minimum total amount of your cart. Carts with a low total amount are not allowed for this type of payment.
