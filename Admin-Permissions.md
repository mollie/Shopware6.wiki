Mollie has lots of features.
Some features are easy to use for everyone, and some features might only be used from a specific list of people.

Shopware has the option to assign custom roles and permissions to users in the Administration.

If you have the Mollie plugin installed, there are new options in these permission sets.

Here is an overview about Mollie permissions:

* Refund Manager
    * VIEW: Allows the user to open the Refund Manager in the Administration.
    * CREATE: Allows the user to create new refunds.
    * DELETE: Allows the user to delete (pending) refunds.

* Subscription
    * VIEW: Allows the user to see subscription in the Administration.
    * EDIT: Allows the user to edit the subscription by pausing, resuming or skipping it.
    * DELETE: Allows the user to cancel running subscriptions.

Some Mollie actions in the order are not part of the Mollie permissions, but use the default
Shopware permission to **edit orders** (Orders > Edit). This includes shipping through Mollie
and cancelling line items.

## Server-side permission checks (since 5.7.0)

Since 5.7.0 the permissions are not only used to show or hide buttons in the Administration.
They are also checked on the server when the action is executed. This applies to users of the
Administration as well as to **integrations** that use the Shopware API (e.g. an ERP system).

Please make sure that the role of the user or the integration contains the permission for the
actions it should execute. Otherwise the API request is denied.

| Action                                                                 | Required permission (role)            | Privilege                          |
|------------------------------------------------------------------------|---------------------------------------|------------------------------------|
| Create a refund                                                        | Refund Manager: CREATE                | `mollie_refund_manager:create`     |
| Cancel a (pending) refund                                              | Refund Manager: DELETE                | `mollie_refund_manager:delete`     |
| Ship an order or line items (Administration, [Shipment API](Shipments#3-shopware-api)) | Orders: EDIT          | `order:update`                     |
| Cancel line items                                                      | Orders: EDIT                          | `order:update`                     |
| Pause, resume or skip a subscription                                   | Subscription: EDIT                    | `mollie_subscription:update`       |
| Cancel a subscription                                                  | Subscription: DELETE                  | `mollie_subscription_custom:cancel` |
| Correct the Mollie IDs of an order                                     | Orders: EDIT                          | `order:update`                     |
| Correct the Mollie data of a subscription                              | Subscription: EDIT                    | `mollie_subscription:update`       |
| Update payment methods (button in the plugin configuration)           | Payment methods: EDIT                 | `payment_method:update`            |

> **Integrations / ERP:** If your ERP reports shipments to Mollie through the
> [Shipment API](Shipments#3-shopware-api), the integration needs the permission to **edit orders**
> (`order:update`). Refunds through the API need the matching Refund Manager permission.
