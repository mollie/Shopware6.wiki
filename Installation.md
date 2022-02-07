
- [Mollie Account](#Mollie-Account)
- [Install Plugin](#Install-Plugin)
  - [Shopware Store](#Shopware-Store)
  - [Manual ZIP File](#Manual-ZIP-File)
  - [Composer](#Composer)
- [Finalizing Steps](#Finalizing-Steps)



### 1. Mollie Account

First you need your own Mollie Account.

Go to [Mollie](https://www.mollie.com/signup/) to create your account.



### 2. Install Plugin

There are 3 ways to install either the latest version of the plugin, or any of the previous versions.
It's up to you to decide what is the most convenient way to keep your systems updated.


#### Shopware Store
Simply login to your Shopware Administration and open the Store for your extensions.
Search for the Mollie plugin, install it and don't forget to activate it afterwards.

> That's it, you're ready to configure it.



#### Manual ZIP File
If you can't use the Shopware Store, or install it on a terminal level (because you're not a developer), then you can
easily download a ZIP file that you can then manually upload and install in your Shopware Administration.

Please see the list of available and official releases here: [GitHub Releases](https://github.com/mollie/Shopware6/releases).

Open the version that you would like to install by clicking on the version title.

On this page, you should see the full changelog and a section that is called "Assets". 
Please download the file that is usually named `MolliePayments-vX.Y.Z.zip`.

Now open your Shopware Administration, navigate to `My extensions` and click on the button `Upload Extension` in the top right corner.
Select your ZIP file and proceed by installing and also activating the plugin, once it's uploaded.

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware6/img/install/upload-extension.png">]()

You could also grab any commit or branch that you want to try from Github - in this case you need to create your own ZIP file to upload
it in the Shopware Backend, or just replace the existing files within your current plugin directory.

> Please note, that only stable and official releases are tested on our side.
There's no guarantee or warranty for pre-releases or self made versions from commits.



#### Composer
If you want to install the Mollie plugin with the Composer package manager, then please use this command within your Shopware (Symfony) root directory of your project.

This will automatically install the latest version of the plugin.

Please keep in mind, you will also need to open your Shopware Administration to install and activate the plugin before it's working.
It's of course also possible to use the built-in CLI commands by Shopware for this.

```ruby 
composer require kiener/mollie-payments-plugin
```

If you want to install an older version, then you can simply provide the version number when installing it.

```ruby 
composer require kiener/mollie-payments-plugin:1.5.8
 ```

> We recommend to not use any wildcards for version numbers in Composer. 
> Please use fixed version numbers and update only on demand to a new plugin version.
> And also test it afterwards - it's important, it's your payment plugin!



### 3. Finalizing Steps
It's time to configure your plugin to make it work in your shop.

The plugin will create new payment methods that can be used like any other payment methods.

> Please keep in mind, that you can only use Mollie payment methods in Shopware, that are unlocked and enabled in your Mollie Dashboard too!

Now configure your LIVE or TEST API keys in the plugin configuration along with a correct "test mode" or "live mode" that you need in this shop.
Also, don't forget to assign your payment methods to your Sales Channel.



### 4. Done
Congratulations, that's it!

You should now be able to create a new order in your Storefront and pay with Mollie.


Please see our advanced section on [Plugin Configuration](Plugin-configuration) to get more out of the plugin
and adjust it to fit your business.


Thank you for being a part of Mollie!

