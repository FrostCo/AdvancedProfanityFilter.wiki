```/////////////////////////////////////////////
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