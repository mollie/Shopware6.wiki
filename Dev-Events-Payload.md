# Payload Events

> Available since plugin version 5.x (Mollie Payments API).

Payload events are dispatched right before a request is sent to the Mollie API. They give
you a mutable payload object, so you can adjust or extend the data (metadata, custom
fields, ...) before it reaches Mollie.

All events live in the namespace of their respective component. See
[Events (Overview)](Dev-Events) for the general concept.

## ModifyCreatePaymentPayloadEvent

Dispatched before a payment is created at Mollie. This is the event to use when you want to
adjust the payment payload (e.g. metadata) before the API call.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\ModifyCreatePaymentPayloadEvent` |
| Getter | `getPayment(): CreatePayment`, `getContext(): Context` |
| Setter | `setPayment(CreatePayment $payment): void` |

```php
use Mollie\Shopware\Component\Payment\Event\ModifyCreatePaymentPayloadEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class MolliePaymentSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            ModifyCreatePaymentPayloadEvent::class => 'onCreatePayment',
        ];
    }

    public function onCreatePayment(ModifyCreatePaymentPayloadEvent $event): void
    {
        $payment = $event->getPayment();
        // adjust the payment payload here, e.g. metadata
        $event->setPayment($payment);
    }
}
```

## ModifyCreateOrderPayloadEvent

Dispatched before an order payload is created at Mollie.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\ModifyCreateOrderPayloadEvent` |
| Getter | `getOrder(): CreateOrder`, `getContext(): Context` |
| Setter | `setOrder(CreateOrder $order): void` |

## ModifyCreatePaymentLinkPayloadEvent

Dispatched before a [payment link](Payment-Links) is created at Mollie.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Payment\Event\ModifyCreatePaymentLinkPayloadEvent` |
| Getter | `getPaymentLink(): CreatePaymentLink`, `getContext(): Context` |
| Setter | `setPaymentLink(CreatePaymentLink $paymentLink): void` |

## ModifyCreateRefundPayloadEvent

Dispatched before a refund is sent to Mollie. In addition to the payload, this event also
exposes the affected order.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Refund\Event\ModifyCreateRefundPayloadEvent` |
| Getter | `getCreateRefund(): CreateRefund`, `getOrder(): OrderEntity`, `getContext(): Context` |
| Setter | `setCreateRefund(CreateRefund $createRefund): void` |

## ModifyCreateSubscriptionPayloadEvent

Dispatched before a subscription is created via the Mollie Subscription API. Use it to
modify and extend the subscription payload.

| | |
|--|--|
| FQCN | `Mollie\Shopware\Component\Subscription\Event\ModifyCreateSubscriptionPayloadEvent` |
| Getter | `getCreateSubscription(): CreateSubscription`, `getContext(): Context` |
