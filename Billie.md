<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/billie.png"/>
</p>

Grow your revenue offering business customers the best checkout experience with their preferred payment methods and flexible terms while you enjoy upfront payment and zero risk, with the leading Buy Now, Pay Later solution for B2B.


- [Configuration](#Configuration)
- [Workflow](#Workflow)
- [Shipping an order](#Shipping-an-order)


## Configuration
Billie is integrated like every other payment method in Shopware.
Just activate it, and make sure it's assigned to your Sales Channels.

Please also verify that the payment method is enabled within your Mollie Dashboard.


## Workflow
When a user starts a checkout with Billie, the Mollie Plugin will send the whole order information (customer + line items) to Billie (Klarna) for further verification.

This means, there is a chance, that Klarna declines the customer due to some risk and identity checks!

If the customer and order is approved by Klarna, your Shopware shop will get the status "authorized" for the payment.

**So why "authorized" and not "paid"?**

Billie works a bit different.

It starts with "authorized". 

To get the money as a merchant from Billie, you need to mark your order as "shipped". 
This will trigger the rest of the payment workflow which includes the transitioning to "paid" and that you get your money.


## Shipping an order

Please see this page for all options on how to ship orders: [Shipments](Shipments)