# Additional Sites for Audio Muting
The following config may be used for sites not officially supported by Advanced Profanity Filter.

### How to use
Copy the following code (or just specific sites) to your Custom Sites config box: Option page > Audio tab > Custom Sites (Advanced):

_Don't forget to hit the "Save" button underneath the box, and then refresh the page to apply the latest settings_
```json
{
  "123movies.mom": [
    {
      "note": "see rule stream.opencdn.co",
      "className": "jw-text-track-container",
      "mode": "element",
      "subtitleSelector": "div.jw-text-track-cue",
      "tagName": "DIV"
    }
  ],
  "gomovies-online.me": [
    {
      "className": "jw-text-track-container",
      "mode": "element",
      "subtitleSelector": "div.jw-text-track-cue",
      "tagName": "DIV"
    }
  ],
  "stream.opencdn.co": [
    {
      "note": "123movies.mom",
      "className": "jw-text-track-container",
      "mode": "element",
      "iframe": true,
      "subtitleSelector": "div.jw-text-track-cue",
      "tagName": "DIV"
    }
  ],
  "www4.tornadomovies.co": [
    {
      "mode": "element",
      "className": "jw-text-track-container",
      "tagName": "DIV",
      "subtitleSelector": "div.jw-text-track-cue"
    }
  ],
  "vumoo.to": [
    {
      "mode": "element",
      "className": "jw-text-track-container",
      "tagName": "DIV",
      "subtitleSelector": "div.jw-text-track-cue"
    }
  ],
}

```