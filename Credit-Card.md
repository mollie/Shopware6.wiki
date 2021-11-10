<p align="center">
  <img src="https://www.mollie.com/external/icons/payment-methods/creditcard.png"/>
</p>


- [Overview](#overview)
- [Configuration](#configuration)
    - [Components](#components)
- [Troubleshooting](#troubleshooting)



## Overview

Mollie allows you to quickly and easily accept payments through credit cards, the most widely used online payment method in the world.
It only takes 10 minutes to start receiving payments through credit card and there are no hidden fees involved. 

You only pay for successful transactions.


## Configuration

Credit Card is integrated like every other payment method in Shopware.
Just activate it, and make sure it's assigned to your Sales Channels.

Please also verify that the payment method is enabled within your Mollie Dashboard.


### Components
If you activate credit card components in the administration, 
the payment process becomes faster for your customers. 
The data for the credit card is directly asked in the checkout process. 

If the customer presses the button "Submit order" the payment process is triggered at Mollie and the customer will be
lead to the checkout finish page of Shopware.

If you deactivate credit card components, your customer will be led to the Mollie payment page. 
Here he may add the credit card number and afterwards he is led back to the checkout finish page of shopware.

Credit card data is never stored in shopware whether components are activated or not.


## Workflow

If the user decides to pay using credit card, he will be redirected to the Mollie page where data can be entered if no credit card components are used.

After a successful payment, the user will be redirected back to your Shopware shop.


## What to consider?

This payment method should just work.
The optional credit card components however can be used to enhance the checkout experience of your customers.





## Troubleshooting
If you have any problems by running credit card, please view the Shopware Logs to see
if an error happened. If so, it might already tell you what went wrong.
Besides this, here are a few things that can go wrong.


#### Components not visible
The components are added to the Shopware default theme.
It has been designed to work as smooth and generic as possible, but due to customizations or usage of different themes it can happen
that the components are not added correctly to the page.

In that case, please let us know what customizations and themes you are using, and we try to help you as good as possible.
