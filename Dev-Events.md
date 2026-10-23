# Events (Overview)

The Mollie plugin dispatches a number of events that let you customize the behaviour of
specific parts of the payment flow.

> Please note: all customizations in this area mean that the plugin is no longer working
> in a way that we have been able to fully test. In case of problems with the plugin, try
> to remove your customizations before contacting support.

Since the switch to the Mollie **Payments API** (plugin version 5.x), the available events
have changed significantly. They are grouped into three categories:

- **[Payload Events](Dev-Events-Payload)** – modify the request payload right before it is
  sent to the Mollie API (payments incl. custom metadata, orders, payment links, refunds,
  subscriptions) and keep your own line items out of the payload (`FilterLineItemEvent`).
- **[Lifecycle Events](Dev-Events-Lifecycle)** – react to steps in the payment and
  subscription lifecycle (payment initialized/created/finalized, payment links, shipments,
  cancellations, subscription started/renewed/cancelled/..., subscription items in the cart).
- **[Flow Builder Events](Dev-Events-Flow-Builder)** – business events that can be used as
  triggers in the Shopware Flow Builder (payment results, webhooks, refunds, subscriptions)
  and the Mollie flow actions.

All events are plain PHP objects that you subscribe to via a standard Symfony
`EventSubscriberInterface`.

## Quick reference

| Event | Page | Since |
|-------|------|-------|
| `ModifyCreatePaymentPayloadEvent` | [Payload Events](Dev-Events-Payload#modifycreatepaymentpayloadevent) | 5.0 (custom metadata since 5.7.0) |
| `ModifyCreateOrderPayloadEvent` | [Payload Events](Dev-Events-Payload#modifycreateorderpayloadevent) | 5.0 |
| `ModifyCreatePaymentLinkPayloadEvent` | [Payload Events](Dev-Events-Payload#modifycreatepaymentlinkpayloadevent) | 5.3.0 |
| `ModifyCreateRefundPayloadEvent` | [Payload Events](Dev-Events-Payload#modifycreaterefundpayloadevent) | 5.0 |
| `ModifyCreateSubscriptionPayloadEvent` | [Payload Events](Dev-Events-Payload#modifycreatesubscriptionpayloadevent) | 5.0 |
| `FilterLineItemEvent` | [Payload Events](Dev-Events-Payload#filterlineitemevent) | 5.5.0 |
| `PaymentInitializedEvent`, `PaymentCreatedEvent`, `PaymentFinalizeEvent` | [Lifecycle Events](Dev-Events-Lifecycle#payment-lifecycle) | 5.0 |
| `PaymentLinkCreatedEvent` | [Lifecycle Events](Dev-Events-Lifecycle#paymentlinkcreatedevent) | 5.3.0 |
| `OrderShippedEvent`, `CancelItemEvent`, `RepairLegacyTransactionEvent` | [Lifecycle Events](Dev-Events-Lifecycle#shipment--transaction) | 5.0 |
| `Subscription*Event` | [Lifecycle Events](Dev-Events-Lifecycle#subscription-lifecycle) | 5.0 |
| `SuccessEvent`, `FailedEvent`, `CancelledEvent` | [Flow Builder Events](Dev-Events-Flow-Builder#payment-events) | 5.0 |
| `WebhookEvent`, `WebhookStatus*Event` | [Flow Builder Events](Dev-Events-Flow-Builder#webhook-events) | 5.0 |
| `RefundStartedEvent` | [Flow Builder Events](Dev-Events-Flow-Builder#refund-events) | 5.0 |
| `PaymentPageFailedEvent` | [Flow Builder Events](Dev-Events-Flow-Builder#failure-mode-no-flow-builder-event) | 5.0 |

## Further extension points

Besides events, the plugin offers a few more ways to adjust its behaviour.

### Hide payment methods in the checkout

The plugin filters the payment methods in the checkout and on the "edit order" page with
so called **payment method removers** (e.g. for Mollie's availability rules or for
vouchers). You can add your own remover by extending `AbstractPaymentRemover`. With
`autoconfigure` enabled, your class is tagged with `mollie.method.remover` automatically.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\MethodRemover\AbstractPaymentRemover` |
| Method | `remove(PaymentMethodCollection $paymentMethods, string $orderId, SalesChannelContext $context): PaymentMethodCollection` |

`$orderId` is empty in the checkout (use the cart) and contains the order ID on the
"edit order" page. Removers only run in the Storefront checkout, in the order pages of the
customer account and for [payment links](Payment-Links).

```php
use Mollie\Shopware\Component\Payment\MethodRemover\AbstractPaymentRemover;
use Shopware\Core\Checkout\Payment\PaymentMethodCollection;
use Shopware\Core\System\SalesChannel\SalesChannelContext;

class MyPaymentRemover extends AbstractPaymentRemover
{
    public function remove(PaymentMethodCollection $paymentMethods, string $orderId, SalesChannelContext $salesChannelContext): PaymentMethodCollection
    {
        // return the collection without the methods you want to hide
        return $paymentMethods;
    }
}
```

### Decorate Mollie routes

The Store API and Admin API routes of the plugin (Apple Pay Direct, PayPal Express,
mandates, POS terminals, subscriptions, refunds, shipments, webhooks, ...) are built on
abstract route classes (e.g. `AbstractCreateRefundRoute`, `AbstractShipOrderRoute`,
`AbstractListSubscriptionsRoute`) with a `getDecorated()` method. You can decorate them the
same way as the routes of the Shopware core.

### Log level

*(since 5.4.0)* The minimum log level of the Mollie log files can be changed with the
container parameter `mollie.logger.level` (default: `info`). If the debug mode is enabled
in the [Plugin Configuration](Plugin-configuration#logger), it overrides this parameter
and always logs on debug level.

```yaml
# config/packages/mollie.yaml
parameters:
    mollie.logger.level: 'warning'
```

### Webhook domain for local development

The environment variable `MOLLIE_SHOP_DOMAIN` sends the webhooks to another (public)
domain, e.g. an ngrok tunnel. See [Webhooks locally](Dev-Webhooks).

## Deprecated

### MollieOrderBuildEvent

> ⚠️ **Deprecated.** This event belonged to the old Mollie **Orders API** and is no longer
> dispatched since the plugin switched to the Payments API (5.x).

Previously this event was dispatched when the payload for the Mollie order request was
built and allowed adjusting a selected list of parameters (e.g. the metadata):

```php
public static function getSubscribedEvents()
{
    return [
        MollieOrderBuildEvent::class => 'onMollieOrderBuild'
    ];
}

public function onMollieOrderBuild(MollieOrderBuildEvent $event)
{
    $event->setMetadata(['custom' => 'my-data']);
}
```

To modify a payload today, use the corresponding **[Payload Event](Dev-Events-Payload)**
instead (e.g. `ModifyCreatePaymentPayloadEvent` / `ModifyCreateOrderPayloadEvent`).
