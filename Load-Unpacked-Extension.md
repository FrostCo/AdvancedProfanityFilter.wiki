# Testing a Development Build

Remember, you should only have one "Advanced Profanity Filter" enabled at a time, so don't forget to disable the current version temporarily.

### Chrome
1. Disable the current version of "Advanced Profanity Filter" at `chrome://extensions`
2. [Load unpacked extension](https://developer.chrome.com/extensions/getstarted)
3. When you are finished, remove the unpacked extension and re-enable the official version

### Firefox
1. Disable the current version of "Advanced Profanity Filter" at `about:addons`
2. [Load temporary Add-on](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Temporary_Installation_in_Firefox)
3. When you are finished, remove the unpacked extension and re-enable the official version

### Opera
[Testing and Debugging](https://dev.opera.com/extensions/testing/)
1. Disable the current version of "Advanced Profanity Filter" (if one is installed)
2. Navigate to `opera:extensions` and click on the "Developer Mode" button
3. Click the "Load Unpacked Extension..." and direct it to the extracted release directory 

# Previous Versions

**WARNING:** This is not recommended or supported. You will miss possible new features and bug fixes. Before trying this, please create an [issue](https://github.com/richardfrost/AdvancedProfanityFilter/issues) if you are having trouble. Old releases are available [here on github](https://github.com/richardfrost/AdvancedProfanityFilter/releases). They are unsigned and are meant to be loaded as unpacked extensions.

### Chrome
1. Remove the current extension (Remember to [take a backup](https://github.com/richardfrost/AdvancedProfanityFilter/wiki#config))
2. Download an older release for Chrome [here](https://github.com/richardfrost/AdvancedProfanityFilter/releases)
3. [Load unpacked extension](https://developer.chrome.com/extensions/getstarted)

_NOTE: You may be prompted often about the use of an unpacked extension._

### Edge

1. Download a package [here on github](https://github.com/richardfrost/AdvancedProfanityFilter/releases)
2. Extract the package to a folder and follow the steps [here](https://docs.microsoft.com/en-us/microsoft-edge/extensions/guides/adding-and-removing-extensions)

_NOTE: You may be prompted often about the use of an unpacked extension._

### Firefox

##### Temporary
1. Remove the current Add-on (Remember to [take a backup](https://github.com/richardfrost/AdvancedProfanityFilter/wiki#config))
2. Download an older release for Firefox [here](https://github.com/richardfrost/AdvancedProfanityFilter/releases)
3. [Load temporary Add-on](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Temporary_Installation_in_Firefox)

NOTE: This will likely have to be repeated each time Firefox runs.

##### Permanent
1. Remove the current Add-on (Remember to [take a backup](https://github.com/richardfrost/AdvancedProfanityFilter/wiki#config))
2. Add a previous version from the [Add-on page](https://addons.mozilla.org/en-US/firefox/addon/advanced_profanity_filter/versions/)
    - If you download the `.xpi` file, you can install it [manually as well](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Alternative_distribution_options/Sideloading_add-ons#Using_Install_Add-on_From_File)
3. Once installed, make sure to open the Add-on's options page and set `Automatic Updates` to `Off`

NOTE: You may be prompted to update the Add-on occasionally, but you shouldn't be forced to update.