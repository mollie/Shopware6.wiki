Refunds in Shopware 6 may be done through administration per order. Just open an order that payment status is paid or
partial refunded Adding a refund (full or partial) last up to 2 hours at mollie. In this time you may cancel the refund
if you want After that the shop webhooks are called and the order payment status of the order is set accoringly to
partial refunded or refunded

## Full refunds

Full refunds may be done, if you set the payment status of an order to refunded. Afterwards mollie is triggered and a
full refund is done.

## Partial refunds

Partial refunds may be done in the administration in the order detail page. There is a new button "Refund through mollie" in
the order lines section

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/ext/partial_refunds_overview_order.png">]()

Clicking on the button opens a new modal with a quick overview over the mollie payments and refunds for this order

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/ext/partial_refunds_modal_open.png">]()

There you may enter an amount that should be refunded. Beware it takes up to 2 hours before a refund is done by mollie. In the meantime the refunds are marked as pending. 

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/ext/partial_refunds_modal_pending_refunds.png">]()

Pending refunds may be cancelled by you in administration or in mollie dashboard. First click the three dots on the right side of your refund. A little context menu opening. Click on "Cancel this refund" and the refund is cancelled at mollie.
