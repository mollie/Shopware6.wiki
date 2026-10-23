<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/directdebit.png"/>
</p>

> ⚠️ **Deprecated:** SEPA Direct Debit is no longer available as a payment method in the checkout
> (since 3.2.0). It can not be used for regular and initial payments anymore.
> Please deactivate the payment method and remove it from your Sales Channels.

SEPA Direct Debit is still used by Mollie internally: for [Subscriptions](Subscription), the renewal
payments of bank-based payment methods (e.g. iDEAL, eps, Bancontact) are charged as SEPA Direct Debit.
This happens automatically, you do not need to activate the payment method in Shopware for this.
