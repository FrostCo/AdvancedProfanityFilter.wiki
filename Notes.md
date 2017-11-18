# Similar Projects
https://github.com/ericwbailey/millennials-to-snake-people
https://chrome.google.com/webstore/detail/youtube-profanity-filter/dnglegpjmiodocfnhbbmlkabckglpmhf/reviews?hl=en

# Forks
https://github.com/RobotCopy/Adieu-Profanity-Filters

# Code Notes
Someone suggested using an XPath like this:

```js
var evalResult = document.evaluate( './/*[not(ancestor-or-self::script or ancestor-or-self::style)]/text()[normalize-space(.) != ""]', node, null, XPathResult.UNORDERED_NODE_SNAPSHOT_TYPE, null );
```