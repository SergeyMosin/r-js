# r-js Quick Reference

**r-js** is a state-first, zero-build, no virtual-DOM mini framework that binds plain JS objects directly to the DOM via HTML attributes and `{{ }}` interpolations.

## Initialization
```js
const state = R(rootElement, initialState, (state, $r) => {
  // Optional: extend $r with helpers/APIs, or initialize state
});
```
- Returns a reactive `Proxy` of `initialState`. Native mutations (`=`, `push`, `splice`, etc.) trigger automatic DOM updates.
- Keep `state` for data only; attach functions, constants, and element refs to `$r`.

---

## Core Directives

| Directive | Syntax / Example | Behavior & Rules |
| :--- | :--- | :--- |
| **Interpolation** | `{{ user.name }}` | Evaluated inside a JS function with limited global scope. |
| **Events** | `on:click="{{count++}}"`<br>`on.async:click="{{await fn()}}"` | `$evt` is the native `Event` object. Use `on.async:*` for async handlers. |
| **Two-way Binding** | `model="{{val}}"`<br>`model.num.lazy="{{num}}"` | Supports `input`, `textarea`, `select`.<br>• Checkbox boolean: `model="{{flag}}"`<br>• Checkbox array: `model="{{arr[]}}" value="a"`<br>• `.num`: casts to number; invalid strings fall back to `0` (`''` stays `''`).<br>• `.lazy`: binds to `change` instead of `input`. |
| **Conditionals** | `if="{{cond}}"`<br>`elif="{{cond2}}"`<br>`else` | Removes elements from DOM when false. `elif` and `else` **must** be immediate next-element siblings. |
| **List Rendering** | `each="{{items => item, idx}}"`<br>`each:start="1"`<br>`each:len="5"`<br>`each:key="id"` | Index alias is optional. Supports `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`.<br>• If `if` and `each` are on the same element, `if` evaluates first.<br>• On components, `item` is auto-injected as **read-write** into component scope. |
| **Element Attributes** | `class="{{a}} {{b}}"`<br>`:src="{{url}}"` | • Prefix `:` defers evaluation to prevent premature browser requests/warnings<br>• Attributes are set using `element.setAttribute('attr-name', val)`. |
| **Element Properties** | `.disabled="{{bool}}"`<br>`.scroll-top="{{pos}}"` | • Convert `camelCase` DOM properties to `kebab-case` (`.scroll-top`).<br>• Properties are directly set using `element.propName = val`. |
| **Component Props** | `p:var-name="{{path}}"`<br>`pr:var-name="{{expr}}"`<br>`ps:var-name="{{val}}"` | **Must use `kebab-case` attributes for `camelCase` state vars.**<br>• `p:*`: Two-way bound for single variables/paths (`{{title}}`, `{{post.title}}`); falls back to read-only for complex expressions (`{{a + b}}`).<br>• `pr:*`: Strictly read-only (including deep properties).<br>• `ps:*`: Scoped one-way **shallow** copy (also usable inline on `if`/`each` blocks). Numeric literals like `p:count="123"` auto-cast to numbers. |
| **Hydration** | `h:text-content="{{title}}"`<br>`h.num:text-content="{{n}}"`<br>`h.bool:hidden="{{flag}}"` | Extracts server-rendered DOM properties into initial reactive state. Modifiers: `.str` (default), `.num`, `.bool`. |
| **Refs** | `ref="$r.myDiv"` | Registers element `Proxy` on `$r` (`$r.` prefix required). Use `$r.myDiv.valueOf()` for raw DOM node. |
| **Element Hooks** | `exec="{{fn()}}"` | `this` is the DOM element `Proxy` (use `this.valueOf()` for raw node).<br>Modifiers: `after`(run after the element is processed), `async`(run asynchronously). |
| **Error Boundary** | `err="{{errMsg = $err.message}}"` | Catches sync and async errors (requires `await` or returned Promise). `$err` is the thrown error. Supports nesting. |
| **Shadow DOM** | `shadow`<br>`shadow="article\|border:1px solid #ccc"` | Works on native elements and components. Default host: `<div style="display:inline;">`. |
| **Dynamic Views** | `view="{{$r.myView}}"` | Registers a view host managed via `$r.updateView(...)`. |
| **Recursion** | `can-recurse` | Disables template recursion guard (e.g., `<r-tree each="{{item.children => item}}" can-recurse>`). |
| **Isolation** | `no-refs` | Blocks a component from accessing global `$r`. |

---

## Components

Defined via `<template id="name">` and instantiated as `<r-name></r-name>` (must be lowercase, contain a hyphen, and have an explicit closing tag).

```html
<!-- Optional default props on template; optional wrap="tag" auto-wraps content -->
<template id="card" wrap="article" pr:type="wide" p:title="Default">
  <script>
    // Runs before creation; mutating/adding props on state is allowed
    function create(state, $r) {
      state.title = state.title.toUpperCase();
    }
    // Runs before destruction
    function kill(state, $r) {}
  </script>
  <h2 class="card-{{type}}">{{title}}</h2>
  <slot></slot>
</template>

<r-card p:title="{{post.title}}">Body content</r-card>
```
- **Module scripts:** `<script type="module">` must explicitly `export function create` and `export function kill`.
- **Component `$r`:** Properties added to `$r` inside a component shadow global `$r` keys.


### Component properties variants

| Variant | Mode | Description |
| ------- | ------- | ----------- |
| `pr:*` | One-way / Read-only | Classic parent → child data flow, but mutations are not allowed from within the component. <br /> Even deep object props are read-only. Example: `pr:title="{{post.title}}"` |
| `p:*` | Two-way or One-way | Simple/single-var expressions like `p:title="{{title}}"` or `p:title="{{post.title}}"` are two-way bound.<br /> Complex expressions like `p:title="{{title + ' ' + subtitle}}"` fallback to read-only mode. |
| `ps:*` | Scoped One-way | Component gets its own **shallow** copy of the data. Because the copy is shallow,<br> object prop mutations will affect the parent. Example: `ps:post="{{post}}"` |

---

## Global `$r` API

| Method | Signature & Description |
| :--- | :--- |
| **`$r.emit`** | `$r.emit(name, payload, bubbles = false)` — Dispatches a custom event from component to parent. |
| **`$r.watch`** | `$r.watch("{{expr}}", callback, immediate = true): boolean` — Watches an expression (use `"{{ [a, b] }}"` for multiple vars). Auto-cleans up on component destroy. |
| **`$r.unwatch`** | `$r.unwatch("{{expr}}", callback): boolean` — Removes a watcher. |
| **`$r.attach`** | `$r.attach(templateId, anchorElement, state?, readyCallback?): stateProxy` — Instantiates and caches a singleton template **after** `anchorElement` (reuses last `state` if null/undefined). |
| **`$r.detach`** | `$r.detach(templateId): boolean` — Removes cached singleton element from DOM. |
| **`$r.updateView`** | `$r.updateView($r.viewEl, html, state?, readOnly?, readyCallback?): stateProxy` — Renders dynamic HTML + state into a `view` host. |

---

## Special Variables & Security
- **Non-reactive variables:** Variables starting with `_` (e.g., `each="{{arr.map(_i => _i + 1) => item}}"`) are excluded from reactive state.
- **Built-in locals:** `$evt` (event listener), `$err` (error boundary), `this` (`exec` hook element proxy).
- **Security:** `r-js` performs **no HTML sanitization or escaping**. All expressions and `view` HTML strings must be trusted.
