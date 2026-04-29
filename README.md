# Three.js with Type-Checked JavaScript, No Build Step

This project shows how to use three.js with fully type-checked JavaScript, with no build step and without requiring anyone you share the code with to install any extra tooling.

The setup relies on browser [import maps](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap), defined in `src/index.html`. These map npm package names to CDN URLs so that you can write normal imports like `import * as THREE from 'three'` and have the browser fetch the modules automatically from esm.sh. No bundler required.

Type-checking is provided by TypeScript. The `jsconfig.json` enables `checkJs` and `allowJs`, pointing at `src/**/*.js`, and includes `@types/three` for the library's type definitions. This means you get autocomplete and compile-time errors in your editor, but the JavaScript files are served unchanged - nothing is compiled.

For local development, [servor](https://npmx.dev/package/servor) serves the `src` directory with automatic reloading on file changes:

However, crucially, none of the DX tooling is needed and you can just send the src directory - it'll still work.
