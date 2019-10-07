## Custom Audio Site Structure
### Element Mode (Default)
| Name                  | Example        | Description                           | Method                          | 
|-----------------------|----------------|---------------------------------------|---------------------------------|
| `tagName` *           | `"DIV"`        | The subtitle node element tag         | `node.tagName`                  |
| `subtitleSelector` ** | `"span > sub"` | Selector for the subtitle text        | `node.querySelector()`          |
| `className`           | `"myClass"`    | Class name found on the subtitle node | `node.className.includes()`     |
| `dataPropPresent`     | `"myData"`     | Check for a data property to be there | `node.dataset.hasOwnProperty()` |
| `hasChildrenElements` | `true`         | Has children elements (Uncommon)      | `node.childElementCount > 0`    |
| `containsSelector`    | `"subs"`       | Has matching children (Uncommon)      | `node.querySelector()`          |

`*` Required  
`**` Used for Filtering

Example:
```json
{
  "www.youtube.com": {
    "className": "caption-window",
    "subtitleSelector": "span.ytp-caption-segment",
    "tagName": "DIV"
  }
}
```

### Video Text Track Cues Mode
| Name               | Example         | Description                           | Method                            | 
|--------------------|-----------------|---------------------------------------|-----------------------------------|
| `videoCueMode`     | `true`          | Enable the mode                       |                                   |
| `videoCueLanguage` | `"en"`          | Text Track language                   | `textTrack.language`              |
| `videoCueSync`     | `1.5`           | [Beta] Adjust Sync +/- (in seconds)   | `cue.startTime + videoCueSync`    |
| `videoSelector`    | `"video.class"` | Selector used to find desired video   | `document.querySelector('video')` |

`*` Required

Example:
```
{
  "www.tntdrama.com": {
    "videoCueMode": true,
    "videoSelector": "video.top-media-element"
  }
}
```

### Text-only Mode
| Name                   | Example        | Description                           | Method                          | 
|------------------------|----------------|---------------------------------------|---------------------------------|
| `textParentSelector` * | `"div.subs"`   | Text Mode: Check if node in parent    | `parent.contains(node)`         |

`*` Required

Example:
```
{
  "www.sonycrackle.com": {
    "textParentSelector": "div.clpp-subtitles-container"
  }
}
```

# Gathering the Required Data
_These instructions were tested with Google Chrome. You may need to alter these steps if you are using a different browser._

1. Find a video that has subtitles, and turn them on.
2. Look for a word in an easy-to-find place in the subtitles to test with (at the beginning, 10:00 minutes, etc). If you prefer not to test with a profane word, temporarily and a clean word to your filter list. Refresh the video page if you added a word.
3. Open the browser's DevTools (F12, CTRL+SHIFT+I, or Right-click on the page and choose "Inspect").
4. Click on the "Sources" tab. On the left panel click on "Content scripts" (You might have to click on the ">>" menu to see it), then expand "Advanced Profanity Filter" and then click on `webFilter.js`.

![DevTools - Content Script Sources](https://user-images.githubusercontent.com/1507205/62095992-6218ff80-b23f-11e9-8f4e-ea3bd743b7da.PNG)

5. Search (CTRL+F) for this function defintion `checkMutationForProfanity`, or specifically this line:
    * ```checkMutationForProfanity(mutation) {```
6. **Right click** on the line number (left side of the pane) and select `Add conditional breakpoint` immediately below the check for forbidden nodes :
    * ```if (!_page.default.isForbiddenNode(node)) {```
    * _Note: If you left click it will instantly add the breakpoint. You can then right-click it and select edit to add the condition._
7. Use the following condition but replace `'word'` with the word you chose from step 2 (keep the single quotes!):
  * ```js
    node.textContent.toLowerCase().includes('word');
    ```
![DevTools - Conditional Breakpoint](https://user-images.githubusercontent.com/1507205/62095994-65ac8680-b23f-11e9-9582-8a7af69ff7d1.PNG)

8. When you hit the breakpoint, type `node` and press enter in the JavaScript console, and then right click on the element and select "Copy element" (or expand it and take a screenshot).
![DevTools - Element Output](https://user-images.githubusercontent.com/1507205/62096035-8d035380-b23f-11e9-8343-782e9f94d857.PNG)

9. That should be all the data that we need, so continue onto the next section to use the data.

# Adding a Custom Audio Site
Feel free to send that in an [issue](https://github.com/richardfrost/AdvancedProfanityFilter/issues/new?assignees=&labels=Enhancement&template=muting_request.md&title=) as formatted in the Required Info section.

## Required Info (Gathered above):
- Domain: `www.youtube.com` (Be specific - this must match exactly)
- Subtitle Element:
```html
<div class="caption-window ytp-caption-window-bottom" id="caption-window-_0" dir="ltr" tabindex="0" aria-live="assertive" lang="en" draggable="true" data-layer="4" style="touch-action: none; text-align: center; left: 50%; width: 525px; margin-left: -262.5px; bottom: 2%;">
  <span class="captions-text" style="overflow-wrap: normal; display: block;">
    <span class="caption-visual-line" style="display: block;">
      <span class="ytp-caption-segment" style="display: inline-block; white-space: pre-wrap; background: rgba(8, 8, 8, 0.75); -webkit-box-decoration-break: clone; border-radius: 4.74375px; font-size: 37.95px; color: rgb(255, 255, 255); fill: rgb(255, 255, 255); font-family: &quot;YouTube Noto&quot;, Roboto, &quot;Arial Unicode Ms&quot;, Arial, Helvetica, Verdana, &quot;PT Sans Caption&quot;, sans-serif;">This is the subtitle text</span>
    </span>
  </span>
</div>
```

### Element Mode Process Walkthrough
When a change (mutation) happens on the page, the filter will:
1. Check to see if the current element is a subtitle, and will proceed if all are true.
    - Check if the tagName is `DIV`
    - Check if the node has the `caption-window` class
    - Check if the node contains a child matching `span.ytp-caption-segment`
2. If all above are true, then the filter will check the text inside the subtitleSelector if present, otherwise it will look at the text inside the node itself.
3. If a blocked word is found, the subtitle will be filtered and the audio will be muted. If its already muted and a blocked word wasn't found, then it will be unmuted.

Once you have you have a Custom Site Config, you can put it to use by visiting the Audio tab in Advanced Profanity Filter's options page. If it doesn't work quite right, feel free to adjust it as necessary, or open an issue.

You can also override the built-in Audio Sites. To see all the built-in Audio Sites, search for `static readonly sites` in [webAudio.ts](https://github.com/richardfrost/AdvancedProfanityFilter/blob/master/src/script/webAudio.ts).

# Firefox
Although the Developer Tools in Firefox are different than Google Chrome, you should still be able to use it for this method. To find `webFilter.js`, open the Developer Tools, navigate to the "Debugger" tab. In the "Sources" tab on the left-hand side, right-click in that pane and click on "Expand all". It will be under a `moz-extension://`. Learn more about [Debugging Content Scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Debugging#Debugging_content_scripts) in Firefox.

# Old Info
_This information may still be useful, but is old_
# Adding to the Filter
_Example: [Adding Hulu Support](https://github.com/richardfrost/AdvancedProfanityFilter/commit/dd80feb15f5f627de48c778345abff5301994933)_

![DevTools - Data Highlight](https://user-images.githubusercontent.com/1507205/62096044-92609e00-b23f-11e9-8b96-570de560ddee.PNG)

### Subtitle Selectors:
This object is constructed of supported domains in the key (example: www.youtube.com), and a value of the child element that holds the actual subtitle text to filter.
```js
  static readonly subtitleSelectors = {
    'www.youtube.com': 'span.ytp-caption-segment'
  }
```
_See [webAudio.ts](https://github.com/richardfrost/AdvancedProfanityFilter/blob/master/src/script/webAudio.ts) for more examples._

### Supported Node:
Check to see if the current node is a supported subtitle/caption node. This should be specific enough to not cause false-positives, but not check everything under the sun for performance reasons. In this example, we check the following:
- The tag is a `div`
- Includes a class named `caption-window`
- Has at least 1 child element that is a `span` with a class named `captions-text`, which in turn has a `span` child with the class `ytp-caption-segment`.

```js
static supportedNode(hostname: string, node: any): boolean {
  switch(hostname) {
    case 'www.youtube.com':
      return !!(node.tagName == 'DIV' && node.className.includes('caption-window') && node.querySelectorAll('span.captions-text span.ytp-caption-segment').length > 0);
  }
```
_See [webAudio.ts](https://github.com/richardfrost/AdvancedProfanityFilter/blob/master/src/script/webAudio.ts) for more examples._