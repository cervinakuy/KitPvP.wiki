### Adding placeholders to the chat format
Due to conflicts with the chat API, all placeholders must use `{}` instead of the typical `%%`. For instance, to access a rank prefix, rather than using `%vault_prefix%`, it must be changed to `{vault_prefix}` in the chat format. Any PlaceholderAPI placeholder can be added to the chat format so long as it uses `{}`.

### Adding rank prefixes to the chat format
Before adding your rank prefix to the KitPvP chat format, ensure you have an installed and configured permissions plugin. Then, the following steps can be performed:

**Requirements**
* PlaceholderAPI
* Vault
* A permissions plugin


**Steps**
* Install the Vault PlaceholderAPI expansion by running `/papi ecloud download Vault`
* Modify the KitPvP chat format in the levels.yml to include `{vault_prefix}` which will insert your rank prefix
  * Sample chat format to include rank prefix: `Format: {level} {vault_prefix} &e{player} &f{message}`
* Restart your server or run `/kp reload` to update the chat format