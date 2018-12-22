```js
# rollup.config.js

import resolve from 'rollup-plugin-node-resolve';
import babel from 'rollup-plugin-babel';

// "rollup": "npx rollup -c",
// 
// "rollup": "^0.68.1",
// "rollup-plugin-babel": "^4.1.0",
// "rollup-plugin-node-resolve": "^4.0.0",

const extensions = [
  '.js', '.jsx', '.ts', '.tsx',
];

export default [{
  input: 'src/eventPage.ts',
  plugins: [
    resolve({ extensions }), // Allows node_modules resolution
    // commonjs(), // Allow bundling cjs modules. Rollup doesn't understand cjs
    babel({ extensions, include: ['src/**/*'] }), // Compile TypeScript/JavaScript files
  ],
  output: [
    { file: 'dist-new/eventPage.js', format: 'esm' },
    {
      file: 'dist-legacy/eventPage.js',
      format: 'iife',
      // https://rollupjs.org/guide/en#output-globals-g-globals
      // globals: {},
    }
  ]
},{
  input: 'src/webFilter.ts',
  plugins: [
    resolve({ extensions }),
    babel({ extensions, include: ['src/**/*'] }),
  ],
  output: [
    { file: 'dist-new/webFilter.js', format: 'esm' }
  ]
},{
  input: 'src/optionPage.ts',
  plugins: [
    resolve({ extensions }),
    babel({ extensions, include: ['src/**/*'] }),
  ],
  output: [
    { file: 'dist-new/optionPage.js', format: 'esm' }
  ]
},{
  input: 'src/popup.ts',
  plugins: [
    resolve({ extensions }),
    babel({ extensions, include: ['src/**/*'] }),
  ],
  output: [
    { file: 'dist-new/popup.js', format: 'esm' }
  ]
}];
```