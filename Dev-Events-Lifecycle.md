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

Dispatched when an order is shipped. You can adjust the shipped items and tracking data.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Shipment\OrderShippedEvent` |
| Getter | `getTransactionId(): string`, `getShippingItems(): ShippingItemCollection`, `getTracking(): ?Tracking`, `getContext(): Context` |
| Setter | `setShippingItems(ShippingItemCollection $items): void`, `setTracking(?Tracking $tracking): void` |

> The tracking accessors still exist, but note that Mollie's Payments API no longer supports
> shipment tracking (since 5.x), so tracking data is not transmitted to Mollie anymore.

### CancelItemEvent

Dispatched when items of an order are cancelled.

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

All subscription lifecycle events extend `SubscriptionActionEvent` and share the same
accessors:
`getSubscription(): SubscriptionEntity`, `getSubscriptionId(): string`,
`getCustomer(): CustomerEntity`, `getCustomerId(): string`,
`getSalesChannelId(): string`, `getContext(): Context`.

They are located in the namespace `Mollie\Shopware\Component\Subscription\Event`:

| Event | Fired when |
|-------|------------|
| `SubscriptionStartedEvent` | A new subscription is started. |
| `SubscriptionRenewedEvent` | A subscription is renewed. |
| `SubscriptionRemindedEvent` | A renewal reminder is sent. |
| `SubscriptionCancelledEvent` | A subscription is cancelled. |
| `SubscriptionEndedEvent` | A subscription ends (e.g. after the last repetition). |
| `SubscriptionPausedEvent` | A subscription is paused. |
| `SubscriptionResumedEvent` | A paused subscription is resumed. |
| `SubscriptionSkippedEvent` | A subscription interval is skipped. |
| `SubscriptionLineItemAddedEvent` | A line item is added to a subscription. |
| `SubscriptionPriceChangeNoticeEvent` | A price-change notice is issued for a running subscription. |

> These subscription events are also exposed as [Flow Builder Events](Dev-Events-Flow-Builder)
> (business events named `mollie.subscription.*`).
