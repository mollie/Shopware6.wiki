# Payment Links

> Available since plugin version 5.3.0.

A payment link lets you send a customer a URL that opens the payment for an existing order.

The main use case is when you **create an order for a customer in the administration
(backend)** and the customer should then pay for it themselves. Instead of collecting the
payment manually, you send them the payment link (for example in the order confirmation
email), and they can complete the payment for their order at any time.

## The route

The plugin registers a storefront route for payment links:

| Property | Value |
|----------|-------|
| Name     | `mollie.pay` |
| Path     | `/mollie/pay/{orderId}` |
| Method   | `GET` |

Opening the link starts a fresh Mollie payment for the given order and redirects the
customer to the Mollie payment page. After the payment, the customer is returned to your
shop as usual.

## Usage in email templates

You can generate the link inside a Shopware email template (or any Twig context that has
access to the order) using `rawUrl`:

```twig
{{ rawUrl('mollie.pay', { 'orderId': order.id }, salesChannel.domains|first.url) }}
```

Place this URL as a button or link in your template so the customer can pay their order
directly.

## Configuration

The behaviour of payment links can be influenced in the plugin configuration:

| Option | Default | Description |
|--------|---------|-------------|
| Allow payment method selection for payment links | OFF | If enabled, the customer can choose the payment method themselves. Only the methods that would also be available in the normal checkout are offered (not every Mollie method). |

See [Plugin Configuration](Plugin-configuration) for details.
