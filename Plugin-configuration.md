## Configuration options

### Live Key / Test Key
This is where you configure the API keys to be used for payments through Mollie. You can use separate keys for each sales channel if you'd like. You can find the API keys in your Mollie dashboard under website profiles. There's an API key for test and one for live payments.

### Test Mode
By enabling test mode through this toggle, all payments within te configured sales channels will be processed in test mode.

### Debug Mode
Whenever you run into some issue and need to provide more data to Mollie's support, the debug mode can help you gather that data. When enabled, every important step in the Mollie process is being logged in the Shopware log.

### Credit Card Components
By enabling credit card components, customers can fill out their credit card information right in your checkout.

### Bank Transfer Due Date Days
Here you can provide your custom due date in days for bank transfers. This due date is sent to Mollie. Mollie will automatically expire a bank transfer payment after the configured amount of days has passed.

### Order Lifetime Days
Here you can provide your custom order lifetime in days orders. This due date is sent to Mollie. Mollie will automatically expire an order created at Mollie after the configured amount of days has passed.

### Toggle failed payment method
Here you can toggle to choose between the standard Shopware failed payments method or use the Mollie failed payments method.
* The Shopware method shows u a failed order page where u can change the payment method by editing the order.
* The Mollie method shows u a "Go back to the store" button or retry in the Mollie payments screen option.