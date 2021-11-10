<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/applepay.png"/>
</p>


Apple Pay allows the customer to simply pay using his assigned credit card in the Apple system.
Thus a payment can be done easily using either password input, Touch ID or even Face ID.


## Minimum Requirements for Apple Pay
Please note, that there are some minimum requirements to be able to use Apple Pay in your shop.


#### Browser Requirements
There are some requirements for customers to use Apple Pay.

They have to use a compatible browser (Safari) on a compatible MAC (or iOS device) that has a Apple Pay card available.

You can test if Apple Pay is available for you by opening this page with your browser: https://applepaydemo.apple.com



## Configuration
The Apple Pay payment method can be enabled in the Shopware payment methods.
Activate it, and make sure it's assigned to your Sales Channels.
Please also verify that the payment method is enabled within your Mollie Dashboard.


> The Mollie plugin will make sure to automatically hide the payment method on the payment selection page, 
if Apple Pay is not available for the customer.


## Usage
If enabled and selected by the user, a redirect to the Mollie payment page will happen as soon as the order is being placed.
The external payment page will then start verifying and executing the payment with Apple Pay.

> Attention - if you want to use Apple Pay as express checkout directly within your shop, please read [Apple Pay Direct](Apple-Pay-Direct).