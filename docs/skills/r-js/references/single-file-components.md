## Single File Components (SFC)

Single File Components in **r-js** are `.html` files containing a `<template id="...">` element and an optional `<script>` block with `create` and `kill` lifecycle hooks. 

Once included in the main HTML document, components are instantiated using `<r-{template-id}></r-{template-id}>`.

### SFC `<template>` files follow inline `<template>` rules like:
- **Unique ID:** `<template>` must have an `id` attribute (e.g., `<template id="sfc1">`), which maps to `<r-sfc1></r-sfc1>`.
- **Single Root Element:** Unless `data-wrap="<tag>"` is specified on `<template>`, the template content **must** have exactly one root HTML element.
- **Single Script Tag:** Include at most **one** `<script>` or `<script type="module">` tag per `<template>`.
- **Lifecycle Hooks:** In `<script type="module">`, use named exports: `export function create(state, helpers)` and `export function kill(state, helpers)`.
---

### Including SFCs in HTML

SFC templates must be present in the DOM before `<r-...></r-...>` custom elements can be used. Choose one of the following inclusion methods:

#### Option 1: Vite + `@rjs-dev/vite-plugin` — Recommended for Dev/Build
The Vite plugin inlines templates at build/dev time and automatically resolves both root-relative (`/`, `@/`) and file-relative (`./`, `../`) `import` and `src` paths. Installation, config and usage detail at https://www.npmjs.com/package/@rjs-dev/vite-plugin

`vite.config.js`:
```js
import { defineConfig } from 'vite';
import rjsPlugin from '@rjs-dev/vite-plugin'

export default defineConfig({
  plugins: [rjsPlugin()]
});
```

`index.html`:
```html
<!-- type="text/rjs" is required when using <embed /> -->
<embed src="components/sfc1.html" type="text/rjs" />

<div id="app">
  <r-sfc1 data-pr:name="{{text}}"></r-sfc1>
</div>
```

#### Option 2: NGINX Server Side Includes (SSI)
Requires `ssi on;` in NGINX and root-relative paths (`/js/utils.js` or `@/js/utils.js`) inside component scripts.

`index.html`:
```html
<!--# include virtual="/components/sfc1.html" -->

<div id="app">
  <r-sfc1 data-pr:name="{{text}}"></r-sfc1>
</div>
```

#### Option 3: PHP Includes
```php
<?php include 'components/sfc1.html'; ?>
```

---

### Complete Component Example

`/components/sfc1.html`:
```html
<template id="sfc1" data-wrap="div">
  <script type="module">
    import { words } from "/js/utils.js";

    export function create(state, $r) {
      state.myName = words.single + " File Component";
    }
  </script>
  Hello {{name}},<br>
  I am {{myName}}!
</template>
```

`/js/utils.js`:
```js
export const words = {
  single: "Single"
};
```
