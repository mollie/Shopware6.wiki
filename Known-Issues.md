Here you can find a list of known issues that we are aware of.

## Webhook error `Non-existent query parameter "embed"` (plugin 5.1 – 5.2)

You may see a failing webhook with a message like this in the logs:

```
Webhook request failed {"transactionId":"...","message":"Error in field embed.
Unprocessable Entity: Non-existent query parameter \"embed\" for this API call.
Did you mean: \"from\"? "}
```

**Cause:** The Mollie payment ID (`id`) stored in the `mollie_payments` custom field of the
**order transaction** is empty. When the plugin then tries to load the corresponding object
from the Mollie API with an empty ID, the request is built incorrectly and Mollie rejects
it with the `embed` error above.

**What to check:** Make sure the `mollie_payments` custom field on the affected order
transaction contains a valid `id` (see [Mollie custom fields](#mollie-custom-fields)
below). If the ID is missing, webhooks and all follow-up steps for that order will fail.

## Mollie custom fields

The `order_transaction` is the actual mapping between Shopware and Mollie: **each Shopware
order transaction corresponds to one payment at Mollie.** The mapping data is stored under
the custom field key **`mollie_payments`** (`Mollie::EXTENSION`).

The keys the plugin uses on the order transaction:

| Key | Meaning |
|-----|---------|
| `id` | **The Mollie payment ID – this is what the plugin uses internally.** If it is empty, the transaction cannot be resolved at Mollie. |
| `orderId` | Legacy fix: only relevant for transactions that were created with the old **Orders API**. It lets the plugin detect whether a transaction was made via the Orders API or the Payments API (e.g. for an order started in 4.x while the merchant applied an update mid-checkout). |
| `thirdPartyPaymentId` | The payment ID at the underlying provider (e.g. PayPal), so merchants can automatically map the payment in their systems. |

### Data duplicated for external systems

Some ERP / WAWI systems (e.g. **JTL**) cannot read from `order_transaction`. Therefore the
plugin additionally **copies the data of the last order transaction into the `order`**
custom fields (also under `mollie_payments`). This is a pure duplication for external
systems – the plugin does **not** use the order-level copy internally.

In addition, another WAWI system expects **fixed, snake_case keys**. For compatibility, the
plugin also provides the following legacy keys (again, only for external systems, not used
internally):

| Legacy key | Corresponds to |
|------------|----------------|
| `payment_id` | Mollie payment ID (`id`) |
| `order_id` | `orderId` |
| `third_party_payment_id` | `thirdPartyPaymentId` |

If these values are missing or empty (for example on orders created or imported by an
external system), follow-up processing can break. External integrations should make sure
the custom fields are populated.

## Other

There are no further known critical issues at the moment (besides the open Github issues).
