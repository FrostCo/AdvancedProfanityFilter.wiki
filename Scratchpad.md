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