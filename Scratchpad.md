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