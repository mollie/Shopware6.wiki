We try our best to give you an amazing experience when connecting to external systems, such as an ERP or Order Management Software.

This page should give you some insights into accessing specific fields that you may need and how to interact with Mollie data.

> If you miss anything, just reach out and we try to add it here!

## Order Data

We store additional information within the `custom fields` in Shopware.
You can use the Shopware API to fetch this data.

> **Changed in 5.x:** Since 5.x the Mollie data is stored in the custom fields of the
> **order transaction** (`order_transaction.customFields.mollie_payments`). This is the data the
> plugin itself uses for the checkout, webhooks, refunds, shipments and everything else.
> Each transaction (payment attempt) of an order has its own data, so please use the latest
> transaction of the order.
>
> The same data is still copied to the custom fields of the **order** for backward compatibility
> with existing integrations. The plugin itself does not use the order custom fields anymore.
> For new integrations, please read the data from the order transaction.

Even though we try to avoid breaking changes, please understand some of these fields as subject to change.
Some of them are for internal use only, and we just started to expose those fields here for further usage.

### Basic Data

Every transaction comes with a few fields that exist for all types of payment methods.

```json
"customFields": {
    "mollie_payments": {
        "id": "tr_xyz",
        "payment_id": "tr_xyz",
        "order_id": "ord_xyz",
        "status": "paid",
        "method": "creditcard",
        "profileId": "pfl_xyz",
        "customerId": "cst_xyz"
    }
},
```

* `payment_id` / `id`: the Mollie payment ID.
* `order_id`: the Mollie order ID. Only set for orders that were created with the Mollie Orders API
  (before 5.x, and some methods like PayPal Express); payments of the Payments API don't have one.

> **Deprecated:** The fields `molliePaymentUrl` and `transactionReturnUrl` of older plugin versions
> are not written anymore since 5.x.

### Refund, Capture and Shipment IDs (since 5.5.0)

The Mollie IDs of refunds, captures and shipments of a payment are stored in the custom fields
of the order (and its transaction), so you can use them e.g. for accounting exports.

The IDs are stored in a DATEV-compatible format: the underscore of the Mollie ID is replaced by a
hyphen (e.g. `re_abc123` becomes `re-abc123`). If there are several IDs, they are combined into a single
value, separated by a comma.

```json 
"customFields": {
    "mollie_payments": {
        "refundIds": "re-abc123, re-def456",
        "captureIds": "cpt-abc123",
        "shipmentIds": "shp-abc123"
    }
},
```

### Correcting Mollie data (since 5.7.0)

In exceptional cases, e.g. when something went wrong during the payment, the Mollie data can be
corrected afterwards in the Administration:

* **Order:** the Mollie Payment ID and Mollie Order ID can be edited in the Mollie tab of the order
  (see [Shipments – Mollie tab of the order](Shipments#Mollie-tab-of-the-order)).
* **Subscription:** the status, the Mollie ID and the assigned order of a subscription can be
  edited in the "Edit Mollie data" card on the subscription detail page.

These changes are only stored in Shopware and are not sent to Mollie.
Wrong IDs break payment status updates, refunds and shipments, so only use this if you are sure.
See [Admin Permissions](Admin-Permissions) for the required permissions.

### PAYPAL / SEPA Reference Numbers

PayPal and SEPA bank transfer payments have additional reference numbers for payments.
These are stored in a separate field for you.
They are displayed in the Administration but can also be accessed through the API.

```json 
"customFields": {
    "mollie_payments": {
        "third_party_payment_id": "REF-123"
    }
},
```

### Credit Card Data (since v3.0.0)
Credit Card payments have additional information about the used credit card.
The data is already anonymized and does not contain critical data.

```json 
"customFields": {
    "mollie_payments": {
        "creditCardLabel": "Mastercard",
        "creditCardHolder": "T. TEST",
        "creditCardNumber": "9399"
    }
},
```

> **Changed in 5.x:** The fields `creditCardAudience`, `creditCardSecurity`, `creditCardFeeRegion`
> and `creditCardCountryCode` are not written anymore.
