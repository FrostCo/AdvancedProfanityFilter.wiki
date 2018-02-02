# Introduction

A userscript is a JavaScript file made to run on web pages, much like a traditional extension/add-on does. Using a tool like [TamperMonkey](https://tampermonkey.net/) will inject the userscript on all pages, which means it will operate very much like the full extension/add-on.

## Major differences:

- No options/configuration screen
  - Workaround: Use the full extension to adjust preferences, and then `Export` your settings through the `Config` tab.
- No storage for configuration, so when the script is updated it will most likely overwrite your settings.
  - Workaround: Save your settings somewhere and replace them if they get overwritten.

## Installation

1. Install a userscript manager (like [TamperMonkey](https://tampermonkey.net/)) in your browser.
2. Click to load the [Advanced Profanity Filter Userscript](https://raw.githubusercontent.com/richardfrost/AdvancedProfanityFilter/master/advanced-profanity-filter.user.js).
3. **Optional**: Export your settings from the full extension and replace the current settings in the script:
    1. Click on the TamperMonkey icon and open the Dashboard, and select the `Installed Userscripts` tab.
    2. Click on the `edit` action for the `Advanced Profanity Filter Userscript` script.
    3. Set `var settings` to the value of your exported settings.
    4. Make sure to save your settings somewhere to prevent them getting overwritten, or disable auto-update of the script through TamperMonkey's Settings tab.