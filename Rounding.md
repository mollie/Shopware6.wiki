<!-- TOC -->
  * [Overview](#overview)
  * [Why are there rounding differences?](#why-are-there-rounding-differences)
  * [When to use this feature?](#when-to-use-this-feature)
  * [What it actually does?](#what-it-actually-does)
  * [How to enable this feature?](#how-to-enable-this-feature)
  * [Rounding items and Refund Manager](#rounding-items-and-refund-manager)
<!-- TOC -->

## Overview

Shopware can use currency settings to calculate how it rounds an order’s grand total.
This includes the number of decimals in your product pricing and the nearest rounding interval, such as 0.50 or 1.00.

These settings can lead to a different grand total than the total sum of line items.
When Mollie cross-checks these amounts and finds that they don’t match, it causes a checkout error.

You can use our built-in rounding feature to avoid rounding issues in your checkout.

When enabled, it adds a separate line item in your Mollie Dashboard for the difference in rounding, and your customers pay the grand total calculated by Shopware.

## Why are there rounding differences?

Every payment sent to Mollie contains the order lines (products, shipping costs, promotions, ...).
Mollie checks that the amounts of these lines add up exactly to the total amount of the payment.
Shopware and the Mollie API calculate prices and taxes differently, so the plugin has to convert
the Shopware order into lines that Mollie accepts. During this conversion rounding differences can occur.

| | Mollie API | Shopware |
|--|------------|----------|
| Tax calculation | Only **horizontal** (per line item) | **Horizontal** and **vertical** (on the sum of the cart) |
| Decimals | Only **2 decimals** per amount | Up to **4 decimals** in prices, depending on the currency settings (plus rounding intervals such as 0.05) |
| Taxes per line item | Only **one tax rate** per line | A line can have **several tax rates**. If the cart contains products with different tax rates, shipping costs and promotions are split proportionally across these tax rates. |

Some examples:

* **Vertical tax calculation:** Shopware calculates the tax on the sum of the cart. Mollie
  needs the tax per line, so the sum of the line taxes can differ by a cent from the tax that
  Shopware calculated.
* **More than 2 decimals:** A product price of 9.9995 has to be rounded to 2 decimals for Mollie.
  With higher quantities, the rounded line totals can differ from the order total.
* **Several tax rates on one line:** Shipping costs or a promotion in a cart with products of 19%
  and 7% contain two tax amounts in Shopware. Mollie only allows one tax rate per line, so the
  plugin sends one line with a mixed tax rate, calculated from the tax amounts of Shopware.
* **Rounding intervals:** The currency settings of Shopware can round the grand total (e.g. to
  0.05 or 1.00), so the grand total differs from the sum of the line items.

The plugin always sends the grand total of Shopware as payment amount, so the customer pays
exactly what Shopware displays. If the converted lines don't add up to this amount, Mollie rejects
the payment. This is what the rounding feature solves: the plugin calculates the difference and adds
it as a separate line item.

## When to use this feature?

We recommend to only use this feature, if you have a special setup when it comes to prices and currency roundings.
This would include product prices with multiple decimals, that could lead to a different rounding values in combination with higher quantities,
but also if you have a special currency configuration in Shopware.

In the Shopware settings of currencies, you could configure roundings and rounding intervals that cause problems like this.

## What it actually does?

If activated, there will always be a rounding line item if the grand total does not match the sum of line items.
This means, that every order will always work! (speaking of the total amount checks).
If you have a bug somewhere in your shop (other plugin, custom coding), this feature would always automatically fix it for you, which means you might not be aware of it.

The good thing is - whatever happens, the customer always pays what Shopware displays in the end :)

> Please note, this line item is only created in Mollie and not in Shopware! Shopware already has the correct totals in its data!

## How to enable this feature?

You can enable the feature in the [plugin configuration](Plugin-configuration).

In addition to this, you can also set a custom line item name and SKU in case you need to technically identify it in other
systems such as ERP systems.

## Rounding items and Refund Manager

We did our best to tell you about existing rounding items also within the Refund Manager.
Full refunds will automatically consider these items, for partial refunds, we've added alerts and notices to help you proceeding manually.
