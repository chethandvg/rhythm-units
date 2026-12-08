# Rhythm units: WebAssembly bindings

WebAssembly build of [rhythm-units](https://github.com/chethandvg/rhythm-units) for browsers and Node. Function names and results are identical to the Rust crate; the shared golden vectors check it in CI.

```bash
npm install @chethandvg/rhythm-units
```

In Node the package is ready as soon as it is loaded, with `require` or with `import`:

```js
const lib = require("@chethandvg/rhythm-units");
console.log(lib.version()); // "0.1.1"
```

The `/web` build is for browsers. It is an ES module that fetches its `.wasm` file from beside itself, so wait for its default export once before calling anything. The bare name below needs a bundler or an import map; a page can also import the file by its path, `pkg/web/rhythm_units_wasm.js`. A bundler that builds for browsers gets this build for the package's bare name too.

```js
import init, * as lib from "@chethandvg/rhythm-units/web";

await init();
console.log(lib.version()); // "0.1.1"
```

If your bundler does not copy the `.wasm` file for you, import it by its path, `@chethandvg/rhythm-units/pkg/web/rhythm_units_wasm_bg.wasm`, and hand its address to the default export: `await init({ module_or_path: url })`.

Both builds come with TypeScript declarations.

## Building from source

These steps are for a clone of the repository, in `bindings/wasm`; the installed package holds only the two builds.

```bash
npm install
npm run build   # pkg/web for browsers, pkg/node for Node
npm test
```

Building needs Rust with the `wasm32-unknown-unknown` target and the `wasm-bindgen` CLI at the version pinned in `Cargo.toml`.
