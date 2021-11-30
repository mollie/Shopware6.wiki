We try our best to provide a great experience with the plugin.
Here is a list about known compatibility issues with other plugins and the final result.


| Plugin | Description | Solution |
| --- | --- | --- |
| Custom Products | Custom Products uses a non-existing "*" as product number. This means that the voucher component of Mollie fails to find a product with that number which leads to an error. | fixed and released with v1.5.6 |
| Order process Shipping method Payment method preselection by ACRIS | There is a so called "circular reference" directly when updating a plugin, or running the shop. This is due to a longer and complex interconnection of both plugins. Mollie tries to change something, so that no problems will exist anymore. | fixed and released with v1.5.6 |
| Vouchers, purchase vouchers & coupons - EasyCoupon | There might be a "Product not found exception", because the EasyCoupon plugin uses a selfmade product number which does not really exist in the system. | Mollie will change the behaviour to a soft-check instead of throwing an error to be more flexible with other plugins. release TBA. |
