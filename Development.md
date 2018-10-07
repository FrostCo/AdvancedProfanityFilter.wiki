## Requirements
* Download the latest [node.js](https://nodejs.org/en/)
* Clone the [repo](https://github.com/richardfrost/AdvancedProfanityFilter) (or your fork)

## Development Environment
```shell
# Getting started
npm install

# Build JS (dist) from TypeScript (src)
npm run build

# Run tests (on JS, make sure to run npm run build before testing)
npm test

# Package Extension Zip
npm run package
```

## Debugging

1. Open the Chrome debugger: __chrome://inspect__
2. Click on `Open dedicated DevTools for Node`
3. In the terminal, run the tests: `npm run debug-test`

#### Options for debugging
* Add `.only` in a test (ex. `describe.only(...)`)
* Add a `debugger;` line to the code
* Add a breakpoint in Chrome Dev Tools