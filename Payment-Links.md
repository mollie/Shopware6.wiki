# Payment Links

> Available since plugin version 5.3.0.

A payment link is a URL that lets a customer pay an **existing order** at any time.
It works for **every order that has a Mollie payment method assigned** – no matter if the
order was placed in the storefront, created in the administration or imported from
another system.

- [Use cases](#use-cases)
- [How it works](#how-it-works)
- [When can an order be paid?](#when-can-an-order-be-paid)
- [Usage in email templates](#usage-in-email-templates)
- [Payment method selection](#payment-method-selection)
- [Configuration](#configuration)
- [Developers](#developers)

## Use cases

### 1. Orders created in the administration

You create an order for a customer in the administration (e.g. after a phone call or an
offer) and select a Mollie payment method. Instead of collecting the payment manually,
you send the customer the payment link, for example in the order confirmation email.
The customer opens the link and pays the order on the Mollie payment page.

A new order created in the administration has the payment status *Open*. Shopware then
asks whether the payment status should be set to *Reminded*. In both cases the order can
be paid with the payment link.

### 2. Second chance payments

A customer places an order in the storefront but does not finish the payment.
The order exists in Shopware, and the payment link lets the customer pay that order
without placing it again.

Whether this is possible depends on how the payment was left:

| What the customer does | Payment status in Shopware | Payment link |
|------------------------|----------------------------|--------------|
| Simply closes the browser tab on the Mollie payment page | stays *Unconfirmed* | ✅ The customer can finish the payment in the shop or open the payment link. |
| Waits too long (usually about 15 minutes) | Mollie expires the payment and sends a webhook, the status becomes *Cancelled* | ❌ |
| Cancels the payment on the Mollie payment page | *Cancelled* | ❌ |
| The payment fails on the Mollie payment page | *Failed* | ❌ |

In the cancelled and failed cases the customer is redirected back to the shop and can
retry the payment there (see "Use Shopware standard behaviour for failed payments" in the
[Plugin Configuration](Plugin-configuration)).

#### Typical setup: payment reminder email

A common way to use payment links for second chance payments:

1. The customer places an order but does not finish the payment.
   The payment status stays *Unconfirmed*.
2. A cronjob, workflow or custom code in your shop sets the payment status of such orders
   to *Reminded* after a certain time. This needs to happen before Mollie expires the
   payment (usually after about 15 minutes), because an expired payment is set to
   *Cancelled* and can no longer be paid with the payment link.
3. A [Flow Builder](Flow-Builder) flow that is triggered when the payment status changes to
   *Reminded* sends an email to the customer: "You have not paid your order yet, please
   pay here", containing the [payment link](#usage-in-email-templates).
4. The customer opens the link and is redirected to the Mollie payment page.

> The plugin does not change the payment status to *Reminded* by itself.
> This step is part of your shop setup.

## How it works

The plugin registers a storefront route for payment links:

| Property | Value |
|----------|-------|
| Name     | `mollie.pay` |
| Path     | `/mollie/pay/{orderId}` |
| Method   | `GET` |

When the customer opens the link, the plugin:

1. Loads the order and checks that it can still be paid (see below).
2. Creates a [Mollie payment link](https://docs.mollie.com/reference/create-payment-link)
   for the order and redirects the customer to the Mollie payment page.
3. After the payment, the customer is returned to the regular Shopware checkout finish
   page and the payment status of the order is updated as usual (webhook, order state
   automation, flows, ...).

The customer does **not** need to be logged in. To show the checkout finish page, the
plugin logs the customer of the order in temporarily and logs them out again right after
the finish page has been loaded.

Opening the link multiple times is fine: the plugin reuses the Mollie payment link that
was already created for the order instead of creating a new one.

Orders with subscription products are supported as well. Paying the order via the
payment link starts the subscription, just like a regular checkout.

## When can an order be paid?

| Situation | Result |
|-----------|--------|
| Payment status of the order is *Open*, *Reminded* or *Unconfirmed* | The customer is redirected to the Mollie payment page. |
| A Mollie payment for the order is already running (status *open* at Mollie) | *(since 5.7.0)* The customer is redirected to the checkout of that running payment, no second payment is created. |
| The order was already paid via the payment link, but the payment status in Shopware is not updated yet | The customer sees the message "This order has already been paid." |
| The payment status is e.g. *Paid*, *Cancelled* or *Failed* | The customer sees the message "This order can no longer be paid." |
| The order has no Mollie payment method | The customer sees the message "This order can no longer be paid." |

In all error cases the customer is redirected to the order overview in their account.

## Usage in email templates

You can generate the link inside a Shopware email template (or any Twig context that has
access to the order) using `rawUrl`:

```twig
{{ rawUrl('mollie.pay', { 'orderId': order.id }, salesChannel.domains|first.url) }}
```

Place this URL as a button or link in your template so the customer can pay their order
directly.

Typical places for the link:

* **Order confirmation** – for orders that you create in the administration and for
  storefront orders whose payment is still *Unconfirmed*.
* **Payment reminder** – set the payment status of the order to *Reminded* and send the
  email with a [Flow Builder](Flow-Builder) flow that is triggered when the payment status
  changes to *Reminded*.

## Payment method selection

By default the payment link only offers the **payment method of the order**.
If a customer chose iDEAL in the checkout, the payment link will also be an iDEAL payment.

If you enable **"Allow payment method selection for payment links"** in the
[Plugin Configuration](Plugin-configuration), the customer can choose the payment method
themselves on the Mollie payment page. Only the methods that would also be available in the
normal checkout of your shop are offered (not every method of your Mollie profile).

Not every payment method is supported by Mollie payment links. The following methods
**cannot** be used in payment links:

* Alma
* Billink
* Bizum
* MobilePay
* SEPA Direct Debit (deprecated)
* Vipps
* Wero
* Payconiq (deprecated)

If the order was placed with one of these methods, the payment link does not restrict the
payment method and Mollie offers all methods that are active in your Mollie profile.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| Allow payment method selection for payment links | OFF | If enabled, the customer can choose the payment method themselves. Only the methods that would also be available in the normal checkout are offered (not every Mollie method). |

See [Plugin Configuration](Plugin-configuration) for details.

## Developers

The payment link can be adjusted with events:

* [`ModifyCreatePaymentLinkPayloadEvent`](Dev-Events-Payload#modifycreatepaymentlinkpayloadevent) –
  modify the request before the payment link is created at Mollie.
* [`PaymentLinkCreatedEvent`](Dev-Events-Lifecycle#paymentlinkcreatedevent) – react after the
  payment link has been created, right before the customer is redirected.
