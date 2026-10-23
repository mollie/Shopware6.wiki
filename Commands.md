This is a list of all available CLI commands.

To start a command please execute it like with the following line (sample command)

<code>php bin/console mollie:my-command...</code>

| Command                                            | Description                                                                                             |
|----------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| <code>mollie:configuration:setup</code>            | Installs and configures the plugin without the need to disable and activate it again.                   |
| <code>mollie:applepay:download-verification</code> | Download the latest Apple Pay Domain Verification File of Mollie: [Apple Pay Direct](Apple-Pay-Direct)  |
| <code>mollie:delete-data</code>                    | *(since 5.x)* Removes all Mollie-owned data: system config, custom field definitions and customer/product custom field values, and unused payment methods. Payment methods still used by orders are only deactivated. Subscriptions, refunds and order data are kept. Create a database backup first. |
| <code>mollie:fixtures:load</code>                  | Install or remove Mollie fixtures (demo data). Groups: `setup`, `data`. Use `--uninstall` to remove them. |
| <code>mollie:subscriptions:renewal-reminder</code> | Processes Subscription renewal reminders of upcoming renewals.                                          |

> **Changed in 5.x:**
> - `mollie:dal:cleanup` has been **removed**.
> - `mollie:fixtures:install` and `mollie:fixtures:uninstall` were replaced by a single
>   `mollie:fixtures:load` command.
> - `mollie:delete-data` was added.

