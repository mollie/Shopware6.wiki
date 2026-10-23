# Flow Builder Events

> Available since plugin version 5.x (Mollie Payments API).

The Mollie plugin registers a set of business events that can be used as **triggers** in
the Shopware [Flow Builder](Flow-Builder). This page lists the technical event names and
their PHP classes, so you can also subscribe to them in your own code.

All events on this page implement Shopware's `FlowEventAware` and `MailAware`, so they can
send emails in a flow. The mail recipient is always the customer of the order or subscription.

See [Events (Overview)](Dev-Events) for the general concept.

## Payment events

Namespace: `Mollie\Shopware\Component\FlowBuilder\Event\Payment`

These events are dispatched when the customer **returns from the Mollie payment page** to
the shop (payment finalize step). They are not dispatched by webhooks.

| Flow event name | Class | Fired when |
|-----------------|-------|------------|
| `mollie.payment.success` | `SuccessEvent` | The customer returns and the payment is successful (e.g. paid, authorized, pending). |
| `mollie.payment.failed` | `FailedEvent` | The customer returns and the payment failed or expired. |
| `mollie.payment.cancelled` | `CancelledEvent` | The customer cancelled the payment on the Mollie payment page. |

All payment events extend `AbstractPaymentEvent`:

| | |
|--|--|
| Getter | `getPayment(): Payment`, `getPaymentId(): string`, `getOrder(): OrderEntity`, `getOrderId(): string`, `getCustomer(): CustomerEntity`, `getCustomerId(): string`, `getSalesChannelId(): string`, `getContext(): Context` |
| Flow / mail data | `order`, `customer`, `payment` (Mollie payment, e.g. ID and status) |

## Webhook events

Namespace: `Mollie\Shopware\Component\FlowBuilder\Event\Webhook`

Every incoming Mollie payment webhook dispatches **two** events:

1. `WebhookEvent` with the flow event name `mollie.webhook_received.All`, **before** the
   payment status is processed. In the Flow Builder this is the trigger
   "Mollie / Webhook Received / All".
2. A status event for the resulting payment status, **after** the payment, order and
   delivery status have been updated. The flow event name follows the pattern
   `mollie.webhook_received.status.<paymentStatus>`.

| Class | Flow event name |
|-------|-----------------|
| `WebhookEvent` | `mollie.webhook_received.All` |
| `WebhookStatusOpenEvent` | `mollie.webhook_received.status.open` |
| `WebhookStatusPendingEvent` | `mollie.webhook_received.status.pending` |
| `WebhookStatusAuthorizedEvent` | `mollie.webhook_received.status.authorized` |
| `WebhookStatusPaidEvent` | `mollie.webhook_received.status.paid` |
| `WebhookStatusFailedEvent` | `mollie.webhook_received.status.failed` |
| `WebhookStatusCancelledEvent` | `mollie.webhook_received.status.canceled` |
| `WebhookStatusExpiredEvent` | `mollie.webhook_received.status.expired` |
| `WebhookStatusRefundedEvent` | `mollie.webhook_received.status.refunded` |
| `WebhookStatusPartiallyRefundedEvent` | `mollie.webhook_received.status.partially_refunded` |
| `WebhookStatusChargebackEvent` | `mollie.webhook_received.status.chargeback` |

> Note the spelling `canceled` (one "l") in the event name of `WebhookStatusCancelledEvent`.
> It follows the payment status of the Mollie API.

All webhook status events extend `WebhookEvent`:

| | |
|--|--|
| Getter | `getPayment(): Payment`, `getPaymentId(): string`, `getOrder(): OrderEntity`, `getOrderId(): string`, `getSalesChannelId(): string`, `getContext(): Context` |
| Flow / mail data | `order`, `payment` (Mollie payment, e.g. ID and status) |

Example subscriber:

```php
use Mollie\Shopware\Component\FlowBuilder\Event\Webhook\WebhookStatusChargebackEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class MyChargebackSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            WebhookStatusChargebackEvent::class => 'onChargeback',
        ];
    }

    public function onChargeback(WebhookStatusChargebackEvent $event): void
    {
        $order = $event->getOrder();
        $molliePaymentId = $event->getPaymentId();
        // e.g. block the customer or inform your accounting
    }
}
```

## Refund events

| Flow event name | Class | Fired when |
|-----------------|-------|------------|
| `mollie.refund.started` | `Mollie\Shopware\Component\FlowBuilder\Event\Refund\RefundStartedEvent` | A refund has been created at Mollie (Refund Manager, API or Flow Builder action). |

| | |
|--|--|
| Getter | `getOrder(): OrderEntity`, `getOrderId(): string`, `getRefund(): RefundEntity`, `getAmount(): float`, `getSalesChannelId(): string`, `getContext(): Context` |
| Flow / mail data | `order`, `refund` (Mollie refund entity), `amount` (refunded amount) |

## Subscription events

All subscription lifecycle events except `SubscriptionLineItemAddedEvent` are available in
the Flow Builder:

`mollie.subscription.started`, `mollie.subscription.renewed`, `mollie.subscription.ended`,
`mollie.subscription.renewal_reminder`, `mollie.subscription.cancelled`,
`mollie.subscription.paused`, `mollie.subscription.resumed`, `mollie.subscription.skipped`,
`mollie.subscription.priceChangeNotice`.

See [Lifecycle Events](Dev-Events-Lifecycle#subscription-lifecycle) for when they are fired,
their accessors and the available flow / mail data.

## Flow actions

Besides the triggers, the plugin provides two **actions** for the Flow Builder:

| Action name | Description |
|-------------|-------------|
| `action.mollie.order.ship` | Ships the order at Mollie. See [Shipments](Shipments). |
| `action.mollie.order.refund` | Refunds the order at Mollie. See [Refunds](Refunds). |

## Failure mode (no Flow Builder event)

| Class | Fired when |
|-------|------------|
| `Mollie\Shopware\Component\FailureMode\PaymentPageFailedEvent` | The payment failed and "Use Shopware standard behaviour for failed payments" is **disabled**, so the customer is sent back to the Mollie payment page to retry. Exposes `getTransactionId()`, `getOrder()`, `getPayment()`, `getSalesChannelContext()`, `getSalesChannelId()`, `getRedirectUrl()`. |

This is a plain event for your own subscribers and can not be used as a trigger in the
Flow Builder.
