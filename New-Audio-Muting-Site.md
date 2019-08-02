_These instructions were tested with Google Chrome. You may need to slightly alter these steps if you are using a different browser._

# Gathering the Required Data
1. Find a video that has subtitles, and turn them on.
2. Look for a word in an easy-to-find place in the subtitles (at the beginning, 10:00 minutes, etc) and add it to your filter list temporarily (to avoid hearing an offensive word). Refresh the video page if you added a word.
3. Open the browser's DevTools (F12, CTRL+SHIFT+I, or Right-click on the page and choose "Inspect").
4. Click on the "Sources" tab. On the left panel click on "Content scripts" (You might have to click on the ">>" menu to see it), then expand "Advanced Profanity Filter" and then click on `webFilter.js`.

![DevTools - Content Script Sources](https://user-images.githubusercontent.com/1507205/62095992-6218ff80-b23f-11e9-8f4e-ea3bd743b7da.PNG)

5. Search for this function defintion `checkMutationForProfanity`, or specifically this line `checkMutationForProfanity(mutation) {`.
6. Right click on the line number (left side) immediately below the check for forbidden nodes
(```if (!_page.default.isForbiddenNode(node)) {```) and select `Add conditional breakpoint`.
7. Use the following condition but replace 'word' with the word from above, (keep the single quotes!):
  - ```js
    node.textContent.toLowerCase().includes('word');
    ```
![DevTools - Conditional Breakpoint](https://user-images.githubusercontent.com/1507205/62095994-65ac8680-b23f-11e9-9582-8a7af69ff7d1.PNG)

8. When you hit the breakpoint, type `node` and press enter in the JavaScript console, and then right click on the element and select "Copy element" (or expand it and take a screenshot).
![DevTools - Element Output](https://user-images.githubusercontent.com/1507205/62096035-8d035380-b23f-11e9-8343-782e9f94d857.PNG)

9. That should be all the data that we need, so continue onto the next section to record the data.

That should be all the data that we need to add support for the video site. Feel free to send that in an [issue](https://github.com/richardfrost/AdvancedProfanityFilter/issues/new?assignees=&labels=Enhancement&template=muting_request.md&title=) as formatted in the Required Info section, or continue on if you'd like to add a Pull Request yourself.

## Required Info (Gathered above):
- Domain (Ex www.youtube.com): `www.youtube.com`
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

# Firefox
Although the Developer Tools in Firefox are different than Google Chrome, you should still be able to use it for this method. To find `webFilter.js`, open the Developer Tools, navigate to the "Debugger" tab. In the "Sources" tab on the left-hand side, right-click in that pane and click on "Expand all". It will be under a `moz-extension://`. Learn more about [Debugging Content Scripts](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Debugging#Debugging_content_scripts) in Firefox.