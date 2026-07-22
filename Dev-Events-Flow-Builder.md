# Flow Builder Events

> Available since plugin version 5.x (Mollie Payments API).

The Mollie plugin registers a set of business events that can be used as **triggers** in
the Shopware [Flow Builder](Flow-Builder). This page lists the technical event names and
their PHP classes, so you can also subscribe to them in your own code.

See [Events (Overview)](Dev-Events) for the general concept.

## Payment events

Namespace: `Mollie\Shopware\Component\FlowBuilder\Event\Payment`

| Flow event name | Class | Fired when |
|-----------------|-------|------------|
| `mollie.payment.success` | `SuccessEvent` | A payment completed successfully. |
| `mollie.payment.failed` | `FailedEvent` | A payment failed. |
| `mollie.payment.cancelled` | `CancelledEvent` | A payment was cancelled. |

## Webhook status events

Namespace: `Mollie\Shopware\Component\FlowBuilder\Event\Webhook`

Every incoming Mollie webhook dispatches a status event. The flow event name follows the
pattern `mollie.webhook_received.status.<paymentStatus>`.

| Class | Payment status |
|-------|----------------|
| `WebhookStatusPaidEvent` | paid |
| `WebhookStatusOpenEvent` | open |
| `WebhookStatusPendingEvent` | pending |
| `WebhookStatusFailedEvent` | failed |
| `WebhookStatusCancelledEvent` | cancelled |
| `WebhookStatusExpiredEvent` | expired |
| `WebhookStatusAuthorizedEvent` | authorized |
| `WebhookStatusChargebackEvent` | chargeback |
| `WebhookStatusRefundedEvent` | refunded |
| `WebhookStatusPartiallyRefundedEvent` | partially refunded |

## Refund events

| Flow event name | Class | Fired when |
|-----------------|-------|------------|
| `mollie.refund.started` | `Mollie\Shopware\Component\FlowBuilder\Event\Refund\RefundStartedEvent` | A refund has been started (also from the API or Flow Builder action). |

## Subscription events

Namespace: `Mollie\Shopware\Component\Subscription\Event`

The subscription lifecycle events are exposed as business events named
`mollie.subscription.<segment>` (e.g. `mollie.subscription.started`,
`mollie.subscription.renewed`, `mollie.subscription.reminded`,
`mollie.subscription.cancelled`, `mollie.subscription.ended`). See
[Lifecycle Events](Dev-Events-Lifecycle) for the full list and their accessors.

## Failure mode

| Class | Fired when |
|-------|------------|
| `Mollie\Shopware\Component\FailureMode\PaymentPageFailedEvent` | The Mollie failure-mode payment page is shown after a failed payment. Exposes `getTransactionId()`, `getOrder()`, `getPayment()`, `getSalesChannelContext()`, `getRedirectUrl()`. |
