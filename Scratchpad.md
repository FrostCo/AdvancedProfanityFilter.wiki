```js
/////////////////////////////////////////////
// NOTES
//
npm install -g bookmarklet
bookmarklet ./advanced-profanity-filter.user.js ./bookmarklet.js


/////////////////////////////////////////////
// Storage
chrome.storage.sync.getBytesInUse(null, function(storageUsage) {
  console.log(storageUsage);
});

chrome.storage.sync.set('words', function(storage) {
  console.log(storage);
});


chrome.storage.sync.get('words', function(storage) {
  console.log(storage);
});

chrome.storage.sync.get(defaults, function(storage){
  console.log(storage);
})

chrome.storage.sync.getBytesInUse('words', function(storageUsage) {
  console.log(storageUsage);
});

// Load config from console
var config = { _words0: {} };
chrome.storage.sync.set(config, () => console.log('Settings saved'));
chrome.storage.sync.get(key, items => {}));
```

# Config
```js
var config = {
  "advancedDomains": [],
  "censorCharacter": "*",
  "censorFixedLength": 0,
  "defaultSubstitutions": [
    "censored",
    "expletive",
    "filtered"
  ],
  "disabledDomains": [],
  "filterMethod": 0,
  "globalMatchMethod": 3,
  "password": null,
  "preserveCase": true,
  "preserveFirst": false,
  "preserveLast": false,
  "showCounter": true,
  "substitutionMark": true,
  "_words0": {
    "ass": {
      "matchMethod": 0,
      "words": [
        "butt",
        "tail"
      ]
    },
    "asses": {
      "matchMethod": 0,
      "words": [
        "butts"
      ]
    },
    "asshole": {
      "matchMethod": 1,
      "words": [
        "butthole",
        "jerk"
      ]
    },
    "bastard": {
      "matchMethod": 1,
      "words": [
        "imperfect",
        "impure"
      ]
    },
    "bitch": {
      "matchMethod": 1,
      "words": [
        "jerk"
      ]
    },
    "cunt": {
      "matchMethod": 1,
      "words": [
        "explative"
      ]
    },
    "dammit": {
      "matchMethod": 1,
      "words": [
        "dangit"
      ]
    },
    "damn": {
      "matchMethod": 1,
      "words": [
        "dang",
        "darn"
      ]
    },
    "fuck": {
      "matchMethod": 1,
      "words": [
        "freak",
        "fudge"
      ]
    },
    "piss": {
      "matchMethod": 1,
      "words": [
        "pee"
      ]
    },
    "pissed": {
      "matchMethod": 0,
      "words": [
        "ticked"
      ]
    },
    "shit": {
      "matchMethod": 1,
      "words": [
        "crap",
        "crud",
        "poop"
      ]
    },
    "slut": {
      "matchMethod": 1,
      "words": [
        "imperfect",
        "impure"
      ]
    },
    "tits": {
      "matchMethod": 1,
      "words": [
        "explative"
      ]
    },
    "whore": {
      "matchMethod": 1,
      "words": [
        "harlot",
        "tramp"
      ]
    },
    "blasted": {
      "matchMethod": 1,
      "words": [
        "woof"
      ]
    },
  }
};

chrome.storage.sync.set(config, () => console.log('Settings saved'));
chrome.storage.sync.get(null, items => {console.log(items)});
```
```js
let config = {
  "advancedDomains": [],
  "censorCharacter": "*",
  "censorFixedLength": 0,
  "defaultSubstitutions": [
    "censored",
    "expletive",
    "filtered"
  ],
  "defaultWordMatchMethod": 0,
  "defaultWordRepeat": false,
  "disabledDomains": [],
  "filterMethod": 0,
  "globalMatchMethod": 3,
  "password": null,
  "preserveCase": true,
  "preserveFirst": true,
  "preserveLast": false,
  "showCounter": true,
  "substitutionMark": true,
  "_words0": {
    "ass": {
      "matchMethod": 0,
      "repeat": true,
      "words": [
        "butt",
        "tail"
      ]
    },
    "asses": {
      "matchMethod": 0,
      "repeat": false,
      "words": [
        "butts"
      ]
    },
    "asshole": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "butthole",
        "jerk"
      ]
    },
    "bastard": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "imperfect",
        "impure"
      ]
    },
    "bitch": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "jerk"
      ]
    },
    "cunt": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "explative"
      ]
    },
    "dammit": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "dangit"
      ]
    },
    "damn": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "dang",
        "darn"
      ]
    },
    "dumbass": {
      "matchMethod": 0,
      "repeat": true,
      "words": [
        "idiot"
      ]
    },
    "fuck": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "freak",
        "fudge"
      ]
    },
    "hell": {
      "matchMethod": 0,
      "repeat": true,
      "words": [
        "heck"
      ]
    },
    "piss": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "pee"
      ]
    },
    "pissed": {
      "matchMethod": 0,
      "repeat": true,
      "words": [
        "ticked"
      ]
    },
    "slut": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "imperfect",
        "impure"
      ]
    },
    "shit": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "crap",
        "crud",
        "poop"
      ]
    },
    "tits": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "explative"
      ]
    },
    "whore": {
      "matchMethod": 1,
      "repeat": true,
      "words": [
        "harlot",
        "tramp"
      ]
    }
  }
}

chrome.storage.sync.set(config, () => console.log('Settings saved'));
chrome.storage.sync.get(null, items => {console.log(items)});
```


```js
// Random
window.___r.comments.models.ASDF.bodyMD
window.___r.comments.models.ASDF.media.richtextContent.document[0].c[0].t
window.___r.comments.models.ASDF.body

data = window.___r.comments.models
Object.keys(data, function(index, value) {
  let orig = data[index].body;
  let clean = filter.replaceText(orig);
  console.log(orig, clean);
})

console.log(window.___r);
let data = node.data.window.___r.comments.models
Object.keys(data).map(function(key) {
  let orig = data[key].body;
  let clean = filter.replaceText(orig);
  console.log(orig, clean);
});
// return false;
return true;

// console.log(filter.counter);
// console.log("in here", node.data);
```

# Other Notes
```
------------------------------------
consolidate.ts

// import Word from './word';

// TODO:
// Advanced Mode (Add to popup and context menu)

// MAYBE:
// Convert from match method numbers to easy names (maybe a hash with values of index?)
// Remove magic numbers for matching methods

// DONE:
// Clean existing words (strip, downcase) - sanitizeWords
// Advanced icon colors
// Remove regexp grouping for first letter
// Repeated - make it per word, or exclude from exact? (Good) - change number of words
// Configurable defaults


// Object.keys(b).length
// 2621

////////////////////////////////////////////////////////////////////////////////////////////////////////////////// var words = ['fuklier','fukliest','fukly','fukn','fuks','fuky','fukz','fuuck','fuuuck','fuuuuck','fuuuuuck','fux','fvck','fvcked','fvckin','fvcking','fvcks','fvckz','fw','fwm','fwu'];
// Sort largest (most specific) first?
// plural?
// Step through each word
// Separate summary for repeat on?

function doConsolidate(words) {
  var wordList = Object.keys(words).sort(function(a, b) {
    return b.length - a.length;
  });

  var output = {};

  for (var i = 0; i < wordList.length; i++) {
    // if exact, try exact repeat?
    var part = Word.buildPartRegexp(wordList[i], false);
    var partRepeat = Word.buildPartRegexp(wordList[i], true);
    var consolidate = {
      part: [],
      partRepeat: []
    };

    for (var n = 0; n < wordList.length; n++) {
      if (n != i) {
        if (part.test(wordList[n])) {
          consolidate.part.push(wordList[n]);
        } else if (partRepeat.test(wordList[n])) {
          consolidate.partRepeat.push(wordList[n]);
        }
      }
    }

    if (consolidate.part.length > 0 || consolidate.partRepeat.length > 0)
    output[wordList[i]] = consolidate;
  }

  return output;
}

// var result = doConsolidate(testCfg.words);

----------------------------------------------------------------------------------


# Typescript mocha

----------------------------------------------------------------------------------
# .nycrc.json
{
  "all": true,
  "branches": 40,
  "cache": false,
  "check-coverage": false,
  "eager": false,
  "exclude": [],
  "extension": [],
  "functions": 40,
  "include": [
    "dist/**/*.js"
  ],
  "instrument": true,
  "lines": 40,
  "per-file": true,
  "report-dir": "coverage",
  "reporter": [
    "lcov",
    "text"
  ],
  "require": [],
  "statements": 40,
  "watermarks": {
    "lines": [40, 80],
    "functions": [40, 80],
    "branches": [40, 80],
    "statements": [40, 80]
  }
}
```