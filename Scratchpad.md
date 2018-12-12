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
    "[ash]": {
      "matchMethod": 0,
      "words": [
        "butt",
        "tail"
      ]
    },
    "[ashes]": {
      "matchMethod": 0,
      "words": [
        "butts"
      ]
    },
    "[ashhole]": {
      "matchMethod": 1,
      "words": [
        "butthole",
        "jerk"
      ]
    },
    "[explative]": {
      "matchMethod": 1,
      "words": [
        "imperfect",
        "impure"
      ]
    },
    "[bench]": {
      "matchMethod": 1,
      "words": [
        "jerk"
      ]
    },
    "[explative]": {
      "matchMethod": 1,
      "words": [
        "explative"
      ]
    },
    "[dangit]": {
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
```js
backupData(name) {
  // Array of backup names?
  let backup = {};
  backup['name'] = this.cfg;

  chrome.storage.local.set(backup, () => {});
}
```

```
------------------------------------
consolidate.ts

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////
var words = ['fuklier','fukliest','fukly','fukn','fuks','fuky','fukz','fuuck','fuuuck','fuuuuck','fuuuuuck','fux','fvck','fvcked','fvckin','fvcking','fvcks','fvckz','fw','fwm','fwu'];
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
```

# Audio/Subtitles

### Example nodes
```html
<!-- Amazon -->
<p style="width: 100%; margin: 0px;">
  <span class="timedTextWindow" style="display: inline-block; background-color: rgba(0, 0, 0, 0); color: rgb(255, 255, 255); padding: 5px;">
    <span class="timedTextBackground" style="display: inline-block; vertical-align: text-bottom; background-color: rgba(0, 0, 0, 0.5); padding: 5px;">
      You don't get off my deck,<br>I'm gonna crack your skull.
    </span>
  </span>
</p>

<!-- Netflix -->
<div class="player-timedtext-text-container" style="display: block; white-space: nowrap; text-align: left; position: absolute; left: 38%; bottom: 14%;">
  <span style="font-size:24px;line-height:normal;font-weight:normal;color:#ffffff;text-shadow:#000000 0px 0px 7px;font-family:Netflix Sans,Helvetica Nueue,Helvetica,Arial,sans-serif;font-weight:bolder">
    -I think this is yours, Rose!
  </span>
  <span style="font-size:24px;line-height:normal;font-weight:normal;color:#ffffff;text-shadow:#000000 0px 0px 7px;font-family:Netflix Sans,Helvetica Nueue,Helvetica,Arial,sans-serif;font-weight:bolder">
    <br>-Thanks, Marinette!
  </span>
</div>

<!-- Plex -->
<div data-dialogue-id="22-285" style="margin: 32.569px 24.948px; min-width: 908.104px;">
  <span style="display: inline-block;">
    <span style="font: 45.314px/52.111px Arial, Arial, Helvetica, sans-serif, &quot;Segoe UI Symbol&quot;; letter-spacing: 0px; opacity: 1; color: rgb(255, 255, 255); text-shadow: rgb(0, 0, 0) 0px 0px 0px, rgb(0, 0, 0) 0px 1px 0px, rgb(0, 0, 0) 0px -1px 0px, rgb(0, 0, 0) 0px 2px 0px, rgb(0, 0, 0) 0px -2px 0px, rgb(0, 0, 0) 0px 3px 0px, rgb(0, 0, 0) 0px -3px 0px, rgb(0, 0, 0) 1px 0px 0px, rgb(0, 0, 0) -1px 0px 0px, rgb(0, 0, 0) 1px 1px 0px, rgb(0, 0, 0) -1px 1px 0px, rgb(0, 0, 0) 1px -1px 0px, rgb(0, 0, 0) -1px -1px 0px, rgb(0, 0, 0) 1px 2px 0px, rgb(0, 0, 0) -1px 2px 0px, rgb(0, 0, 0) 1px -2px 0px, rgb(0, 0, 0) -1px -2px 0px, rgb(0, 0, 0) 2px 0px 0px, rgb(0, 0, 0) -2px 0px 0px, rgb(0, 0, 0) 2px 1px 0px, rgb(0, 0, 0) -2px 1px 0px, rgb(0, 0, 0) 2px -1px 0px, rgb(0, 0, 0) -2px -1px 0px;">
      You have one hour.‌
    </span>
  </span>
  <br>
  <span style="display: inline-block;">
    <span style="font: 45.314px/52.111px Arial, Arial, Helvetica, sans-serif, &quot;Segoe UI Symbol&quot;; letter-spacing: 0px; opacity: 1; color: rgb(255, 255, 255); text-shadow: rgb(0, 0, 0) 0px 0px 0px, rgb(0, 0, 0) 0px 1px 0px, rgb(0, 0, 0) 0px -1px 0px, rgb(0, 0, 0) 0px 2px 0px, rgb(0, 0, 0) 0px -2px 0px, rgb(0, 0, 0) 0px 3px 0px, rgb(0, 0, 0) 0px -3px 0px, rgb(0, 0, 0) 1px 0px 0px, rgb(0, 0, 0) -1px 0px 0px, rgb(0, 0, 0) 1px 1px 0px, rgb(0, 0, 0) -1px 1px 0px, rgb(0, 0, 0) 1px -1px 0px, rgb(0, 0, 0) -1px -1px 0px, rgb(0, 0, 0) 1px 2px 0px, rgb(0, 0, 0) -1px 2px 0px, rgb(0, 0, 0) 1px -2px 0px, rgb(0, 0, 0) -1px -2px 0px, rgb(0, 0, 0) 2px 0px 0px, rgb(0, 0, 0) -2px 0px 0px, rgb(0, 0, 0) 2px 1px 0px, rgb(0, 0, 0) -2px 1px 0px, rgb(0, 0, 0) 2px -1px 0px, rgb(0, 0, 0) -2px -1px 0px;">
      I can't delay it any longer.‌
    </span>
  </span>
</div>

<!-- Or -->

<div class="layer layer0">
  <div class="an an2">
    <div data-dialogue-id="10-6471" style="margin: 29.097px 50px; min-width: 1820px;">
      <span style="display: inline-block;">
        <span style="font: 40.483px/46.556px Arial, Arial, Helvetica, sans-serif, &quot;Segoe UI Symbol&quot;; letter-spacing: 0px; opacity: 1; color: rgb(255, 255, 255); text-shadow: rgb(0, 0, 0) 0px 0px 0px, rgb(0, 0, 0) 0px 1px 0px, rgb(0, 0, 0) 0px -1px 0px, rgb(0, 0, 0) 0px 2px 0px, rgb(0, 0, 0) 0px -2px 0px, rgb(0, 0, 0) 1px 0px 0px, rgb(0, 0, 0) -1px 0px 0px, rgb(0, 0, 0) 1px 1px 0px, rgb(0, 0, 0) -1px 1px 0px, rgb(0, 0, 0) 1px -1px 0px, rgb(0, 0, 0) -1px -1px 0px, rgb(0, 0, 0) 1px 2px 0px, rgb(0, 0, 0) -1px 2px 0px, rgb(0, 0, 0) 1px -2px 0px, rgb(0, 0, 0) -1px -2px 0px, rgb(0, 0, 0) 2px 0px 0px, rgb(0, 0, 0) -2px 0px 0px, rgb(0, 0, 0) 2px 1px 0px, rgb(0, 0, 0) -2px 1px 0px, rgb(0, 0, 0) 2px -1px 0px, rgb(0, 0, 0) -2px -1px 0px, rgb(0, 0, 0) 2px 2px 0px, rgb(0, 0, 0) -2px 2px 0px, rgb(0, 0, 0) 2px -2px 0px, rgb(0, 0, 0) -2px -2px 0px, rgb(0, 0, 0) 3px 0px 0px, rgb(0, 0, 0) -3px 0px 0px, rgb(0, 0, 0) 3px 1px 0px, rgb(0, 0, 0) -3px 1px 0px, rgb(0, 0, 0) 3px -1px 0px, rgb(0, 0, 0) -3px -1px 0px, rgb(0, 0, 0) 3px 2px 0px, rgb(0, 0, 0) -3px 2px 0px, rgb(0, 0, 0) 3px -2px 0px, rgb(0, 0, 0) -3px -2px 0px, rgb(0, 0, 0) 4px 0px 0px, rgb(0, 0, 0) -4px 0px 0px, rgb(0, 0, 0) 4px 1px 0px, rgb(0, 0, 0) -4px 1px 0px, rgb(0, 0, 0) 4px -1px 0px, rgb(0, 0, 0) -4px -1px 0px, rgb(0, 0, 0) 5px 0px 0px, rgb(0, 0, 0) -5px 0px 0px;">
          Oh, my God! Oh, my God!‌
        </span>
      </span>
    </div>
  </div>
</div>

<!-- Vudu -->
<!-- Parent: div#subtitleContainer -->
<div style="position: absolute; white-space: pre; top: 83%; left: 10%; width: 90%; text-align: left;">
  <span class="subtitles" style="padding: 0.3vh; display: inline-block;">
    Isn't that... isn't that odd, now?
  </span>
</div>

<!-- Youtube -->
<div class="caption-window ytp-caption-window-bottom" id="caption-window-_315" dir="ltr" tabindex="0" aria-live="assertive" lang="en" draggable="true" data-layer="4" style="touch-action: none; text-align: left; left: 50%; width: 276px; margin-left: -138px; bottom: 2%;">
  <span class="captions-text">
    <span style="background: rgba(8, 8, 8, 0.75); -webkit-box-decoration-break: clone; border-radius: 2.78889px; font-size: 22.3111px; color: rgb(255, 255, 255); fill: rgb(255, 255, 255); font-family: &quot;YouTube Noto&quot;, Roboto, &quot;Arial Unicode Ms&quot;, Arial, Helvetica, Verdana, &quot;PT Sans Caption&quot;, sans-serif;">
      &nbsp;
      <span class="caption-visual-line">I don't feel like parting with</span>
      &nbsp;<br>&nbsp;
      <span class="caption-visual-line">it.</span>
      &nbsp;
    </span>
  </span>
</div>
```

### Other Notes
```js
    'www.fandangonow.com': {
      // FandangoNow modifies the actual subtitle element
      cleanAudio: (node => {filter.cleanAudioText(node.parentElement, 'P');}),
      supportedNode: (node => {return !!(node.tagName == 'P' && node.parentElement && node.parentElement.className.includes('player-caption-text-container'));})
    }, // Removed nodes don't have a parent. :/ so it just removes the 'P'

    'moviesanywhere.com': {
      cleanAudio: function(node) {filter.cleanAudioAmazon(node);},
      supportedNode: function(node) {return !!(node.tagName == 'P' && node.querySelectorAll('span.timedTextWindow > span.timedTextBackground').length > 0)}
    },
```