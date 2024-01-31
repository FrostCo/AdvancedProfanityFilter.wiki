Advanced Profanity Filter supports [Managed Policies](https://www.chromium.org/administrators/configuring-policy-for-extensions/) for centralized configuration. For a full list of config/policy options, please see `schema.json`.

## Supported Environments
Currently managed configuration/policy is only supported on Google Chrome. Depending on demand, additional browser support may follow in the future.

## Build Desired Config/Policy
1. Open the extension's Options page
2. Configure the extension to fit your needs (settings, words, etc.)
3. From the Options page Open the Javascript console in the browser's "Dev Tools" (Right-click > Inspect)
4. In the Javascript console run the following:
    ```js
    managedConfig = true;
    ```
    - _Note: This variable won't stay around, so either set it to false or refresh the page to revert back to normal_
5. Navigate to the Config tab and check the box for "Inline editor"
6. You should now see your configuration output as a Policy config that you can import in the Google Admin Console

### Additional Options
There are a few special options availabe for managed configuration/policy use:
- `_managed`: Choose level of restriction for managed config
  - `0`: None - _No managed storage, not applicable/useful when using manged storage_
  - `1`: Defaults - _Provide default values but allow everything to be changed_ **(WIP)**
  - `2`: Partial - _lock values for provided keys, others can be changed_ **(WIP)**
  - `3`: All - _Lock all values to provided keys or defaults, no changes allowed_
- `_openOptionsOnInstall`: Control whether the extension's Options page should be opened on installation
  - `true`: Open the extension's Options page on installation (default)
  - `false`: Do not open the extension's Options page on installation (default)
