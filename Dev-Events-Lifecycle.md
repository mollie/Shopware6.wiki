# Lifecycle Events

> Available since plugin version 5.x (Mollie Payments API).

Lifecycle events let you react to steps in the payment and subscription flow, for example
to run custom logic before the customer is redirected to the payment provider, or after a
subscription is renewed.

See [Events (Overview)](Dev-Events) for the general concept and
[Payload Events](Dev-Events-Payload) for modifying the request payload.

## Payment lifecycle

### PaymentInitializedEvent

Dispatched when a payment is initialized.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\PaymentInitializedEvent` |
| Getter | `getTransactionDataStruct(): TransactionDataStruct`, `getContext(): Context` |

### PaymentCreatedEvent

Dispatched after the payment has been created at Mollie and **before** the customer is
redirected to the payment provider. Use this to execute custom logic before the redirect.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\PaymentCreatedEvent` (extends `PaymentInitializedEvent`) |
| Getter | `getRedirectUrl(): string`, `getPayment(): Payment`, `getRequestDataBag(): RequestDataBag` |

### PaymentFinalizeEvent

Dispatched when the payment is finalized (customer returns from the payment page).

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\PaymentFinalizeEvent` |
| Getter | `getPayment(): Payment`, `getContext(): Context` |

### PaymentLinkCreatedEvent

Dispatched after a [payment link](Payment-Links) has been created.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\PaymentLinkCreatedEvent` (extends `PaymentInitializedEvent`) |
| Getter | `getPaymentLinkUrl(): string` |

## Shipment & transaction

### OrderShippedEvent

Dispatched after a shipment has been reported to Mollie and the delivery status in Shopware
has been updated. The event contains the shipped items and the tracking data. It is meant
for reacting to a shipment (e.g. notifying another system); changing the items in a
listener has no effect on the shipment that was already sent to Mollie.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Shipment\OrderShippedEvent` |
| Getter | `getTransactionId(): string`, `getShippingItems(): ShippingItemCollection`, `getTracking(): ?Tracking`, `getContext(): Context` |

> Tracking data is only transmitted to Mollie for orders that still use the Mollie Orders API
> (e.g. orders placed before 5.x). For payments of the Payments API (since 5.x) Mollie does not
> support shipment tracking, so the tracking data is only available in the event.

### CancelItemEvent

Dispatched after line items of an order have been cancelled at Mollie.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Shipment\CancelItemEvent` |
| Getter | `getTransactionId(): string`, `getContext(): Context` |

### RepairLegacyTransactionEvent

Dispatched when a transaction from an older plugin version is repaired.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Transaction\Event\RepairLegacyTransactionEvent` |
| Getter | `getTransaction(): OrderTransactionEntity`, `getOrder(): OrderEntity`, `getContext(): Context` |

## Subscription lifecycle

All events are located in the namespace `Mollie\Shopware\Component\Subscription\Event`.

### SubscriptionActionEvent (base class)

All subscription lifecycle events (except `SubscriptionLineItemAddedEvent`, see below)
extend the abstract class `SubscriptionActionEvent`. They are regular Shopware business
events, so they can be used as triggers in the [Flow Builder](Flow-Builder) and can send
emails to the customer of the subscription.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Subscription\Event\SubscriptionActionEvent` |
| Getter | `getSubscription(): SubscriptionEntity`, `getSubscriptionId(): string`, `getCustomer(): CustomerEntity`, `getCustomerId(): string`, `getSalesChannelId(): string`, `getContext(): Context`, `getName(): string`, `getMailStruct(): MailRecipientStruct` |
| Implements | `FlowEventAware`, `MailAware`, `CustomerAware`, `SalesChannelAware`, `SubscriptionAware` |
| Flow / mail data | `subscription` (Mollie subscription entity), `customer` (customer entity) |
| Mail recipient | the customer of the subscription |

The event name (`getName()`) is `mollie.subscription.<segment>`:

| Event | Event name | Fired when |
|-------|------------|------------|
| `SubscriptionStartedEvent` | `mollie.subscription.started` | A new subscription is started, after the first payment was confirmed by the webhook. |
| `SubscriptionRenewedEvent` | `mollie.subscription.renewed` | A subscription is renewed (renewal webhook from Mollie). |
| `SubscriptionEndedEvent` | `mollie.subscription.ended` | A subscription is completed at Mollie (e.g. after the last repetition). Dispatched right after `SubscriptionRenewedEvent`. |
| `SubscriptionRemindedEvent` | `mollie.subscription.renewal_reminder` | A renewal reminder is due (scheduled task, see "Reminder period before renewal" in the [Plugin Configuration](Plugin-configuration#subscriptions)). |
| `SubscriptionCancelledEvent` | `mollie.subscription.cancelled` | A subscription is cancelled (by the customer, the Store API or the Administration). |
| `SubscriptionPausedEvent` | `mollie.subscription.paused` | A subscription is paused. |
| `SubscriptionResumedEvent` | `mollie.subscription.resumed` | A paused subscription is resumed. |
| `SubscriptionSkippedEvent` | `mollie.subscription.skipped` | An upcoming renewal is skipped. |
| `SubscriptionPriceChangeNoticeEvent` | `mollie.subscription.priceChangeNotice` | The price of a subscription product changed and the customer is notified (only with "Notify customer and migrate after notice period", scheduled task). |

> The plugin installs default flows with email templates for
> `mollie.subscription.renewal_reminder` ("Mollie Subscription Renewal Reminder") and
> `mollie.subscription.priceChangeNotice` ("Mollie Subscription Price Change Notice").

Example subscriber:

```php
use Mollie\Shopware\Component\Subscription\Event\SubscriptionCancelledEvent;
use Mollie\Shopware\Component\Subscription\Event\SubscriptionRenewedEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class MySubscriptionSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            SubscriptionRenewedEvent::class => 'onRenewed',
            SubscriptionCancelledEvent::class => 'onCancelled',
        ];
    }

    public function onRenewed(SubscriptionRenewedEvent $event): void
    {
        $subscription = $event->getSubscription();
        $customer = $event->getCustomer();
        // e.g. inform your ERP about the renewal
    }

    public function onCancelled(SubscriptionCancelledEvent $event): void
    {
        $subscriptionId = $event->getSubscriptionId();
        // ...
    }
}
```

### SubscriptionLineItemAddedEvent

Dispatched once per subscription line item **every time the cart is recalculated**.
Useful for extensions that need to react to subscription products in the cart (e.g.
additional surcharges, custom messages, analytics). This is **not** a business event and
can not be used in the Flow Builder.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Subscription\Event\SubscriptionLineItemAddedEvent` |
| Getter | `getLineItem(): LineItem`, `getSalesChannelContext(): SalesChannelContext` |
