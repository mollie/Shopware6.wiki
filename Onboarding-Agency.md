Hi,

We know how it is, if you want to install a payment plugin when developing a shop, but yeah...it's not running that smooth!
And so we did our best to offer you an amazing experience with a plugin that simply does what it should, and also offers you a great development experience!

Here is a short guide to get you onboarded:

- [Mollie Account](#1-mollie-account)
- [Install Plugin](#2-install-plugin)
- [Configure API Keys](#3-configure-api-keys)
- [Configure Payment Methods](#4-configure-payment-methods)
- [Start Testing](#5-start-testing)
- [Receiving Status Updates from Mollie](#6-receiving-status-updates-from-mollie)
- [Advanced Setups](#7-advanced-setups)
  - [Receive Webhooks locally](#1-receive-webhooks-locally)
  - [Apple Pay Direct locally](#2-apple-pay-direct-locally)
  - [Subscriptions locally](#3-subscriptions-locally)
  - [Use Dev-Fixtures](#4-use-dev-fixtures)


### 1. Mollie Account

First you need your own Mollie Account.

Go to [Mollie](https://www.mollie.com/signup/) to create your account.

This should not take a lot of time and you should already be able
to test the plugin, while your account is being verified.

### 2. Install Plugin

First, please start with the installation of the plugin.

There are different ways to do this.
The most convenient ones for you would be the installation from the list of official release or as a composer package.

* [Stable Releases](Installation-Github.md)
* [Composer Installation](Installation-Composer.md)


### 3. Configure API Keys

It's time to configure your plugin to make it work in your shop.

The plugin will create new payment methods that can be used like any other payment methods.

> Please keep in mind, that you can only use Mollie payment methods in Shopware, that are unlocked and enabled in your Mollie Dashboard too!

Now configure your LIVE or TEST API keys in the plugin configuration along with a correct "test mode" or "live mode" that you need in this shop.

### 4. Configure Payment Methods

In Shopware 6, you have to activate payment methods, and also assign them to your Sales Channels.
Once you do this, you should be able to see your Mollie Payment methods in your shop.

### 5. Start Testing

Mollie provides a simple Sandbox mode to start testing.
Open the plugin configuration and enable the "Test Mode" for your Sales Channel.

If you now start a payment in your shop, you should already see the sandbox page, where you can easily decide what should happen in your test scenario.

### 6. Receiving Status Updates from Mollie

Mollie notifies your shop about payment status updates.
This means Mollie needs to be able to communicate with your Shopware 6 shop.

There is not a lot that you need to do, if you are already live.
If you are still in a staging environment with your shop, you might need to allow Mollie to access it.

Please read more here: [Required Webhooks](Webhooks.md)

If you are developing locally, please see our advanced setup below to learn how to easily receive webhooks on your local machine.


### 7. Advanced Setups

#### 1. Receive Webhooks locally

If you want to receive Mollie webhooks locally on your developer machine, please read our separate guide on this:  [Local Webhooks](Dev-Webhooks.md)


#### 2. Apple Pay Direct locally

If you develop Apple Pay Direct features for your customer, you can fully test this on your local machine.
Please read our separate guide on this:  [Apple Pay Direct Development](Dev-Apple-Pay.md)


#### 3. Subscriptions locally

If you develop subscription features for your customer, you can fully test this on your local machine.
Please read our separate guide on this:  [Subscription Development](Dev-Subscriptions.md)

#### 4. Use Dev-Fixtures

We have provided a couple of development fixtures for you.
This is fully optional, but helps if you want to get started in a fast way.
It though requires this plugin to be installed as well: https://github.com/basecom/FixturesPlugin

Once ready, just run this command to install all fixtures, or a handful of them.
Please note, you need the development dependencies to be installed first.

```ruby 
make dev
make fixtures
```

Congratulations, you should now see all kinds of products in your Shopware shop.

If you only want to install a few of the fixtures, feel free to use these commands directly

```ruby 
# activates and assigns payment methods for your Sales Channels
php bin/console fixture:load:group mollie-setup

# Installs demo data such as categories, products and users
php bin/console fixture:load:group mollie-demodata
```

In Shopware 6, you have to activate payment methods, and also assign them to your Sales Channels.
Once you do this, you should be able to see your Mollie Payment methods in your shop.

### 5. Start Testing

Mollie provides a simple Sandbox mode to start testing.
Open the plugin configuration and enable the "Test Mode" for your Sales Channel.

If you now start a payment in your shop, you should already see the sandbox page, where you can easily decide what should happen in your test scenario.

### 6. Receiving Status Updates from Mollie

Mollie notifies your shop about payment status updates.
This means Mollie needs to be able to communicate with your Shopware 6 shop.

There is not a lot that you need to do, if you are already live.
If you are still in a staging environment with your shop, you might need to allow Mollie to access it.

Please read more here: [Required Webhooks](Webhooks.md)

Congratulations, you are ready to go!

Please see our advanced section on [Plugin Configuration](Plugin-configuration) to get more out of the plugin and adjust it to fit your business.

Thank you for being a part of Mollie!



