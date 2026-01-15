This is a list of all available CLI commands.

To start a command please execute it like with the following line (sample command)

<code>php bin/console mollie:my-command...</code>

| Command                                            | Description                                                                                             |
|----------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| <code>mollie:configuration:setup</code>            | Installs and configures the plugin without the need to disable and activate it again.                   |
| <code>mollie:dal:cleanup</code>                    | Cleaning and compressing unused Mollie data in your database. Please create a backup before             |
| <code>mollie:applepay:download-verification</code> | Download the latest Apple Pay Domain Verification File of Mollie.: [Apple Pay Direct](Apple-Pay-Direct) |
| <code>mollie:fixtures:install</code>               | Sets up the Mollie Payments demo data fixtures.                                                         |
| <code>mollie:fixtures:uninstall</code>             | Removes the Mollie Payments demo data fixtures.                                                         |
| <code>mollie:subscriptions:renewal-reminder</code> | Processes Subscription renewal reminders of upcoming renewals                                           |

