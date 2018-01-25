# Getting Started

Welcome to AdvancedProfanityFilter, a profanity filter built for Chrome and Firefox.

# Settings

### Filter Settings
There are three modes for the filter to operate in, each with different sub-settings to fine-tune your experience.

#### Censor Mode
In Censor mode, actions are taken to hide offensive words through masking them in some fashion. Here is a run down of options and an explanation of each.

* **Preserve First Letter** - This option will preserve the first letter of a word/phrase, but mask the other letters with a chosen placeholder (Default: `*`).
* **Censor Character** - Set the character to mask letters with. (Default: `*`).
* **Fixed Length** - Set a fixed length for words masked by the filter. If No fixed length is selected, the word will be the original length. This may help to make it difficult to guess what the word was. (Default: `No fixed length`)

#### Substitution Mode
In Substitution mode, offensive words are replaced by a less offensive synonym. In this mode most of the settings you do will be in the "Words" tab, where you can fine-tune your list of words/phrases and what you would like to replace them with.

#### Remove Mode
When selected, the offensive word will simply be removed completely from the page, with no indicator that it was ever there. Note that this can sometimes lead to strange sentences.

### Global Matching Method
The matching method will dictate how the filter matches words from the word list. By default, the `Partial Match` mode is selected. _All matching methods are case-insensitive_.

* **Exact Match** - Requires a full match, which means it only matches words as defined in the word list.  
* **Partial Match** - Will match part of a word, so if a word defined in the list is part of a word, it will be filtered.
* **Whole Match** - Like the partial match, except this mode will apply to the entire word, not just the part of the word that matches.

### General Settings
These settings apply to both the **Censor** and **Substitution** filter modes:
* **Show number of filtered words** - Show a counter on the extension button with the number of filtered words.