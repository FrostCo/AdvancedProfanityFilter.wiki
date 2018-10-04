# Getting Started

Welcome to AdvancedProfanityFilter, a profanity filter built for Chrome, Firefox, and Opera.

# Settings

### Filter Settings
There are three modes for the filter to operate in, each with different sub-settings to fine-tune your experience.

#### Censor Mode
In Censor mode, actions are taken to hide offensive words through masking them in some fashion. Here is a run down of options and an explanation of each.

* **Preserve First Letter** - This option will preserve the first letter of a word/phrase, but mask the other letters with a chosen placeholder (Default: `*`).
* **Preserve Last Letter** - Like the previous option, except this will preserve the last letter of a word/phrase.
* **Censor Character** - Set the character to mask letters with. (Default: `*`).
* **Fixed Length** - Set a fixed length for words masked by the filter. If No fixed length is selected, the word will be the original length. This may help to make it difficult to guess what the word was. (Default: `No fixed length`)

#### Substitution Mode
In Substitution mode, offensive words are replaced by a less offensive synonym. In this mode most of the settings you do will be in the "Words" tab, where you can fine-tune your list of words/phrases and what you would like to replace them with.

* **Preserve case** - Preserve the original case of the filtered word. (Default: `Enabled`)
* **Mark substituted words** - Marks substituted words by surrounding them with `[` and `]`.

#### Remove Mode
When selected, the offensive word will simply be removed completely from the page, with no indicator that it was ever there. Note that this can sometimes lead to strange sentences.

### Global Matching Method
The matching method will dictate how the filter matches words from the word list. By default, the `Partial Match` mode is selected. _All matching methods are case-insensitive_.

* **Exact Match** - Requires a full match, which means it only matches words as defined in the word list.  
* **Partial Match** - Will match part of a word, so if a word defined in the list is part of a word, it will be filtered.
* **Whole Match** - Like the partial match, except this mode will apply to the entire word, not just the part of the word that matches.
* **Per-Word Match** - This allows you to specify one of the above match methods for each word, which gives you a lot more power to customize the filter for your needs.
* **Regular Expression Match** - This is an advanced method that only can be applied per word. It is a blank slate for creating a regular expression and will not be auto-escaped like the other methods. All entries will be `gi`. Here are examples of how to re-create a the exact and partial match methods for the word `word`:
  * Exact: `\b(w)ord\b`
  * Partial: `(w)ord`

### General Settings
These settings apply to both the **Censor** and **Substitution** filter modes:
* **Show number of filtered words** - Show a counter on the extension button with the number of filtered words.

# Words
The words tabs allow you to perform several actions (Some options are unavailable based on other settings):

* Add new words/phrases
* Remove existing words/phrases
* Set the match method for an existing word (Only when `Per-Word Match` is selected)
* Match repeated characters in words
* Add a new substitution for a word (Only when filter in `Substitution` mode)
* Remove an existing substitution for a word (Only when filter in `Substitution` mode)
* Words/phrases can also be added by selecting them on a web page and then choosing the `Add selection to filter` option from the context (right-click) menu.

# Domains
This tab allows you to control domains that the filter will be disabled (whitelisted) on, or which domains to use the Advanced mode on.

### Advanced Mode:
Advanced mode for domains that are particularly hard to filter.
  - To add a domain to the list, go the Advanced Domains on the "Domains" tab on the options page.
  - **WARNING**: This mode can break webpages and result in lower performance. Use only when the filter isn't working on a page.

### Disabled (Whitelist):

Control which domains the filter should not run on. To whitelist Google.com and all its sub-domains, simply add `google.com`. If you want to just whitelist Gmail, you can add `mail.google.com`.

When browsing a web page, you can also disable the filter for the current domain from the context (right-click) menu.

_Note: Do not include the protocol (ex. `http://`), or anything after the domain name._

# Config
This tab allows you to control your configuration for the filter.

* **Export** - Export your current settings as a JSON object. Useful if you want to backup your settings or share them with others.
* **Import** - Import settings as a JSON object. **WARNING** There are almost no protections in place when you import a bad config, so before importing I recommend taking a backup (Export) just in case.
* **Restore Defaults** - This restores all settings back to their defaults. (_NOTE: This will export your current config before restoring defaults_)

### Password
At the bottom of the page there is a prompt for you to set a password to protect the Options and Pop-up pages. This may be useful to keep others from modifying your settings for the extension. This does not prevent a user from disabling or removing the extension. This is not a secure mechanism. Your password is stored in plain-text, so do not reuse an established password.

* To set a password: Enter the desired password in the box and click `Set`. You will now be prompted for the password when opening the Options page.
* To remove a password: Leave the password box blank and click `Set`.
* If you forget your password, please contact me for information on how to recover it.