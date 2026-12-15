# r-js

#### A state-first, no-build, standards-based JavaScript mini framework.

* There is No build step
* HTML is the API.
* State is the source of truth.
* if you know HTML and JavaScript, you already know r-js.

---

### Core Principles

* **State-first** – mutate plain JS objects, DOM updates automatically
* **Explicit data flow** – bindings are visible in markup
* **Deterministic updates** – small API, predictable behavior
* **Performance by design** – update only what actually changes

---

### Quick Example

```html
<div id="app" hidden>
  Count: {{count}}
  <button on:click="{{count++}}">+</button>
</div>

<script src="https://cdn.jsdelivr.net/gh/SergeyMosin/r-js@latest/dist/r.min.js"></script>
<script>
  R(document.getElementById('app'), {
    count: 0
  });
</script>
```

---

### Installation

```bash
npm i @rjs-dev/core

# or create a new project ( https://github.com/SergeyMosin/r-js-create )
npm create @rjs-dev
```

---

### Features

- Reactive plain objects (deep mutation tracking)
- `{{ expression }}` text interpolation (plain JS)
- Two-way binding with `model`
- Event listeners `on:click`, `on:keyup`, etc.
- Conditional rendering `if` / `elif` / `else`
- List rendering `each`
- Partial list rendering `each:start` / `each:len`
- Lightweight components via `<template id="…">` + `<r-…>`
- Read-only `pr:*` and two-way `p:*` props
- Shadow DOM support per component
- Error boundaries `err`
- `$r` global + scoped refs & utilities
- Dynamic views `view` + `$r.updateView($r.view, html, state)`
- Component events via `$r.emit()`
- Singleton(reusable) components via `$r.attach()/$r.detach()`
- Component lifecycle: `create()` / `kill()`
- Per-element lifecycle hooks `exec` / `exec.async`
- SSR friendly hydration from pre-rendered HTML (`h:*`)
- No dependencies
- Router-agnostic (Bring Your Own Router)

---

### Distribution Notes (release modes)

* `r.min.js`/`r.min.mjs` – production build ( smallest size, minimal logging )
* `r.stg.min.js`/`r.stg.min.mjs` – staging build ( verbose logging, see [/src/errors.js](/src/errors.js) )

---

### Documentation

* Quick Start Guide - [/docs/references/quick-start.md](/docs/references/quick-start.md)
* Detailed Docs - [/docs/references/documentation.md](/docs/references/documentation.md)
* Examples - [/docs/examples/](/docs/examples/)
  
**Other refs:**
* Error Codes (Production Mode)  - [/src/errors.js](/src/errors.js)
* TypeScript declaration file - [/dist/r.d.ts](/dist/r.d.ts)

---

### Size

* Around `42KB` minified (depending on build type)
* ~ `16KB` minified + gzipped

---

### Status

**v0.16.0 - API Testing (closed beta)**

API and features are nearly finalized.

Outstanding items:
- List `hydration` not yet implemented or tested.

---

### Companion Packages

- Vite plugin for r-js - [@rjs-dev/vite-plugin](https://www.npmjs.com/package/@rjs-dev/vite-plugin)
-  Installer for the r-js AI Agent Skill - [@rjs-dev/create-skill](https://www.npmjs.com/package/@rjs-dev/create-skill)

---

### Security

- `{{ expressions }}` run as JavaScript functions
- `view` HTML is rendered as-is (trusted content only!)
- r-js performs no HTML escaping or sanitization.

---

### License & Usage

### Usage Rights

* Free to use for **personal and commercial projects**
* Intended for **building web applications**

### Restrictions

You may **not**:

* Use r-js code or concepts to create other frameworks
* Train AI systems to generate frameworks based on r-js
* Reuse internal architecture, hooks, or mechanisms for framework development

See COPYRIGHT.txt for full legal restrictions.

---

### Ownership

**© Sergey Mosin** | <sergey@srgdev.com> | www.srgdev.com

All rights reserved.
