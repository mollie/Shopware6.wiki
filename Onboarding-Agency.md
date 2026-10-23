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
    - [1. Receive Webhooks locally](#1-receive-webhooks-locally)
    - [2. Apple Pay Direct locally](#2-apple-pay-direct-locally)
    - [3. Subscriptions locally](#3-subscriptions-locally)
    - [4. Use Dev-Fixtures](#4-use-dev-fixtures)
    - [5. Swagger for Storefront and Headless](#5-swagger-for-storefront-and-headless)

### 1. Mollie Account

First you need your own Mollie Account.

Go to [Mollie](https://www.mollie.com/signup/) to create your account.

This should not take a lot of time and you should already be able
to test the plugin, while your account is being verified.

### 2. Install Plugin

First, please start with the installation of the plugin.

There are different ways to do this.
The most convenient ones for you would be the installation from the list of official release or as a composer package.

* [Stable Releases](Installation-Github)
* [Composer Installation](Installation-Composer)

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

> If you run your tests on a local system. Please note that "localhost" is not supported by Mollie. Please create a custom domain e.g. with your local /etc/hosts file, also add it to the domains of your Shopware sales channel, and use this one in your browser.

### 6. Receiving Status Updates from Mollie

Mollie notifies your shop about payment status updates.
This means Mollie needs to be able to communicate with your Shopware 6 shop.

There is not a lot that you need to do, if you are already live.
If you are still in a staging environment with your shop, you might need to allow Mollie to access it.

Please read more here: [Required Webhooks](Webhooks)

If you are developing locally, please see our advanced setup below to learn how to easily receive webhooks on your local machine.

### 7. Advanced Setups

#### 1. Receive Webhooks locally

If you want to receive Mollie webhooks locally on your developer machine, please read our separate guide on this:  [Local Webhooks](Dev-Webhooks)

#### 2. Apple Pay Direct locally

If you develop Apple Pay Direct features for your customer, you can fully test this on your local machine.
Please read our separate guide on this:  [Apple Pay Direct Development](Dev-Apple-Pay)

#### 3. Subscriptions locally

If you develop subscription features for your customer, you can fully test this on your local machine.
Please read our separate guide on this:  [Subscription Development](Dev-Subscriptions)

#### 4. Use Dev-Fixtures


We have provided a couple of test fixtures for you.
This is fully optional, but helps if you want to get started in a fast way.

Once ready, just run this command to install all fixtures, or a handful of them.

```ruby 
# Install all fixtures like products, categories and assign all payment methods to the storefront
php bin/console mollie:fixtures:load

# Uninstall the fixtures again
php bin/console mollie:fixtures:load --uninstall
```

If you only want to install a group of the fixtures, pass the group as argument

```ruby 
# activates and assigns payment methods for your Sales Channels 
php bin/console mollie:fixtures:load setup

# Installs demo data such as categories, products, customers, vouchers and subscription products
php bin/console mollie:fixtures:load data
```

> **Changed in 5.x:** The former commands `mollie:fixtures:install` (with the options `--setup` / `--data`)
> and `mollie:fixtures:uninstall` were replaced by `mollie:fixtures:load`. See [Commands](Commands).

#### 5. Swagger for Storefront and Headless

If you want to develop and test API requests and response in an easy way, then we have prepared a custom Swagger project in our "Tests" folder.
This comes with an easy to use docker-compose.yml file (just check out the makefile in this folder).

The Swagger page contains 2 views, 1 for the Storefront and API and 1 for Headless integrations.
We did try to add everything that might be related to things you would usually test, and also added instructions and setup guides on these pages.

You can of course also use other API calls that are not integrated on this page (this ist just a sample for typical cases).

You should be able to start using the Shopware API within 2 minutes if you already have Docker installed.

#### 6. Storefront Artifacts

Since 5.0 the plugin uses the Shopware default Javascript build for the Storefront and Administration.
If you install the plugin from the sources, please build the Javascript like for every other plugin.
More information: [Development Artifacts](Dev-Artifacts)
