
- [Mollie Account](#Mollie-Account)
- [Install Plugin](#Install-Plugin)
- [Finalizing Steps](#Finalizing-Steps)



### 1. Mollie Account

First you need your own Mollie Account.

Go to [Mollie](https://www.mollie.com/signup/) to create your account.



### 2. Install Plugin
There are 2 ways to install this plugin.

Either use the official Shopware Plugin store, or download a release, version or pre-release on GitHub and install it manually.




#### Shopware Store
1.  Download our plugin in the Shopware store or in the Plugin Manager in your Shopware Backend
2.  Install and Activate the plugin


#### Github Installation
You download a version from GitHub.
Please use the attached ZIP files (MolliePayments-vX.Y.Z.zip) from the list of available releases: [GitHub Releases](https://github.com/mollie/Shopware6/releases).

You can also grab any commit or branch you want to try - in this case you need to create your own ZIP file to upload
it in the Shopware Backend, or just replace the existing files within the plugin directory.

> Please note, that only stable and official releases are tested on our side.
There's no guarantee or warranty for pre-releases or selfmade versions from commits.

If you have your version, please install and activate the plugin.



### 3. Finalizing Steps
It's time to configure your plugin to make it work in your shop.

The plugin will create Shopware payment methods that can be used like any other payment methods.

> Please keep in mind, that you can only use payment methods in Shopware, that are unlocked and enabled in your Mollie Dashboard.

Now configure your LIVE or TEST API keys in the plugin configuration, setup "test mode" or "live mode" and assign your
Shopware payment methods to your Sales Channel.



### 4. Done
Congratulations, that's it!
If you now enable the new payment methods and assign them to your sales channel, it should already work.

Please see our section on [Plugin Configuration](Plugin-configuration) to get more out of the plugin
and adjust it to fit your business.


Thank you for being a part of Mollie!

