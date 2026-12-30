# r-js Documentation

**r-js** is a **state-first, data-driven mini framework**  that connects plain JavaScript objects directly to the DOM using attributes and text interpolations.

No virtual DOM. No build step required. No JSX. Expressions are plain JavaScript.

## Simple App Example

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.jsdelivr.net/gh/SergeyMosin/r-js@latest/dist/r.min.js"></script>
  <script>
    document.addEventListener("DOMContentLoaded", () => {
      const state = R(document.getElementById("app"), {
        count: 0,
        name: "World"
      });
    });
  </script>
</head>
<body>
  <div id="app" hidden>
    <h1>Hello {{name}}!</h1>
    <p>Count: {{count}}</p>
    <button on:click="{{count++}}">Increment</button>
  </div>
</body>
</html>
```
_

## 1. Initialization – `R(root, initialState, create?)`

```js
const state = R(rootElement, initialStateObject, optionalCreateFn?)
```

- Returns → **reactive Proxy** of your state
- Mutations (`state.xxx = …`, `push`, `splice`, etc.) → automatic DOM updates

**Optional third argument** — initialization function (can be used to extend `$r` or modify state):

```js
R(app, state, (state, $r) => {
  $r.log = console.log.bind(console);
  $r.format = (n) => n.toFixed(2);
  $r.api = { fetchData: async () => { … } };
});
```
_

## 2. Template Expressions `{{ expression }}`

```html
<div>Hello {{user.name}}, you have {{items.length}} items.</div>
<div>Price: ${{price * quantity}} ({{(price*quantity).toFixed(2)}})</div>
```

Expressions are evaluated inside **JavaScript functions** with limited access to the global scope.

_

## 3. Core Directives (HTML API)

| Directive | Purpose  | Example  |
| --- | --- | --- |
| `on:*` | Event listener | `<button on:click="{{count++}}">` |
| `model` | Two-way input binding | `<input model="{{message}}" />` |
| `if` | Conditional rendering | `<div if="{{show}}">…</div>` |
| `elif` | Conditional rendering (else if) | `<div elif="{{someVar===123}}">…</div>` |
| `else` | Conditional rendering | `<div else>…</div>` |
| `each` | List rendering | `<li each="{{items => item, index}}">{{index+1}}. {{item.name}}</li>` |
| `each:start` | Partial List rendering (start) | `<li each="{{items => item}}" each:start="2">{{item.name}}</li>` |
| `each:len` | Partial List rendering (length) | `<li each="{{items => item}}" each:len="3">{{item.name}}</li>` |
| `each:key` | List item equality checks | `<li each="{{arr => item}}" each:key="prop">{{item}}</li>` |
| `p:*` | Component prop (read-write) | `<r-my-input p:value="{{form.name}}">` |
| `pr:*` | Component prop (read-only) | `<r-card pr:title="{{post.title}}">` |
| `ps:*` | Scoped prop initializer | `<div if={{cond}} ps:some-prop="initial value">` |
| `wrap` | Auto wrap multi-element templates | `<template id="btn" wrap="button">...</template>` |
| `h:*`| Hydrate / extract state from HTML | `<span h.num:text-content="{{count}}">42</span>` |
| `ref` | Register an element ref on global or component-scoped `$r` | `<div ref="$r.myDiv">…</div>` |
| `can-recurse` | Disable template recursion check | `<r-item each="{{item.children => item}}" can-recurse>...</r-item>` |
| `no-refs` | Block component access to global `$r` | `<r-comp no-refs></r-comp>` |
| `exec` | Element lifecycle hook | `exec="{{status='loading'}}"` |
| `.*` | Element property setter | `<button .disabled="{{isDisabled}}">Click Me</button>` |
| `err` | Error boundary | `<div err="{{error=$err.message}}">{{$r.risky()}}</div>` |
| `shadow` | Enable Shadow DOM | `<r-comp shadow>` |
| `view` | Register an element as `view` host | `<div view="{{$r.myView}}"></div>` |

---

### Event Listeners – `on:*`

```html
<button on:click="{{count++}}"></button>
<button on.async:click="{{await fn()}}"></button>
<button on:click="{{count += $evt.shiftKey ? 10 : 1}}">+1 or +10</button>
<div on:custom="{{someVar = $evt.detail}}"></div>
```

- Special `$evt` var is native event object
- Async listeners use `on.async:*`

---

### Input Bindings – `model`

```html

<input model="{{title}}" />
<!-- `.num` is number modifier -->
<input model.num="{{number}}" />

<!-- `.lazy` modifier sets var on `change` event -->
<textarea model.lazy="{{longText}}"></textarea>

<!-- single/boolean checkbox -->
<input type="checkbox" model="{{flag}}" />

<!-- multiple choices(array), suffix var name with `[]` -->
<input type="checkbox" model="{{items[]}}" value="a" />
<input type="checkbox" model="{{items[]}}" value="b" />
<input type="checkbox" model="{{items[]}}" value="c" />

<input type="radio" model="{{speed}}" value="low">
<input type="radio" model="{{speed}}" value="medium">
<input type="radio" model="{{speed}}" value="high">

<!-- single var select -->
<select model="{{flag}}">
  <option value="off">Off</option>
  <option value="on">On</option>
</select>

<!-- multiple options are supported -->
<select multiple model="{{items}}">
  <option>a</option>
  <option>b</option>
  <option>c</option>
</select>
```

#### Model Modifiers

| Modifier | Description                                  | Supported Inputs              |
| -------- | -------------------------------------------- | ----------------------------- |
| `.num`   | Cast input value to a number                 | `input`, `textarea`, `select` |
| `.lazy`  | Bind to `change` event  (instead of `input`) | `input`, `textarea`           |

- Modifiers can be chained, e.g. `model.num.lazy="{{someNumber}}"`
- `.num` modifier is best effort or fail to `0` (except `empty strings`).

#### `.num` value casting

| Input Value     | Result     |
| --------------- | ---------- |
| `''`            | `''`       |
| `'0.0'`         | `0`        |
| `'.5'`          | `0.5`      |
| `'123.000'`     | `123`      |
| `'123.0001'`    | `123.0001` |
| `'000123.0001'` | `123.0001` |
| `'10px'`        | `0`        |
| `'abc'`         | `0`        |

---

### Conditional Rendering – `if` / `elif` / `else`

```html
<div if="{{role === 'admin'}}">Admin panel</div>
<div elif="{{role === 'guest'}}">Guest panel</div>
<div else>Access denied</div>
```
- Elements are **removed from the DOM** when `condition` is `false`.
- `else` / `elif` elements MUST be the **Next Element Siblings**.

---

### List Rendering – `each`

```html
<ul>
  <li each="{{todos => todo, index}}">
    {{index+1}}. {{todo.title}}
    <button on:click="{{todos.splice(index,1)}}">Remove</button>
  </li>
</ul>
```

- Syntax `{{ array => alias [, index] }}`
- Supports most native array mutations: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`.
- Works on native elements **and components**
- When used on components the item is **automatically injected** in **read-write mode** into the component scope.
- When combined with `if` on the same element, the `if` is evaluated **before** `each`

#### List Rendering Modifiers

| Modifier | Description |
|---|---|
| `.start` | Start rendering from this index |
| `.len` | Only render at most this many items |
| `.key` | Identifies list items by the specified property during updates and reordering |

```html
<!-- skips the first item -->
<li each="{{todos => todo}}"
    each:start="1">
  {{todo.title}}
</li>

<!-- renders at most 5 items starting at index set by var `pos` -->
<li each="{{todos => todo}}"
    each:start="{{pos}}"
    each:len="5">
  {{todo.title}}
</li>

<!-- use `todo.id` for tracking and equality checks -->
<li each="{{todos => todo}}"
    each:key="id">
  {{todo.title}}
</li>
```

---

### Attribute value bindings – `attr-name="{{expr}}"`

```html
<div class="{{myClass}} other-class" ></div>

<!-- conditional expression -->
<div class="{{ someVar === 1 ? myClass : 'other-class' }}"></div>

<!-- deferred evaluation, use `:` prefix (prevent HTTP requests to invalid url) -->
<img :src="{{imageUrl}}" />

```
- Everything inside `{{ }}` is considered a JS expression/variable.
- Multiple expressions on a single attribute are supported, e.g. `class="{{class1}} {{class2}}"`
- Attributes are set using `element.setAttribute('attr-name', val)`.

#### Deferred/lazy attribute evaluation

Attribute names can be prefixed with a colon (`:`) to defer evaluation on attributes like `src`, `style`, etc. This prevents invalid requests, errors, and warnings when browsers try to evaluate dynamic attribute values before they are resolved by the r-js runtime.

| Use-case | Description |
|---|---|
| `<img :src="{{imageUrl}}"/>` | Prevents an invalid request to the literal `{{imageUrl}}` URL |
| `<div :style="color: {{color}}">test</div>` | Prevents "Error in parsing value for ‘color: {{color}}’. Declaration dropped."|

---

### Element property bindings – `.prop="{{expr}}"`

Use the `.`(dot) prefix to bind to DOM element properties including non-reflected DOM properties. 

```html
<div .hidden="{{isHidden}}">Content</div>

<button .disabled="{{isDisabled}}">Click me</button>

<div .scroll-top="{{scrollTop}}"></div>
```
- Everything inside `{{ }}` is considered a JS expression/variable.
- Important: camelCase property names must be written in kebab-case in HTML markup, e.g. `.scroll-top` instead of `.scrollTop`
- Properties are set directly using `element.prop = value`.

---

### Error Boundary — `err`

```html
<div err="{{error=$err.message}}">
  Risky computation: {{1n / 0n}}
</div>
```
* The special variable `$err` is the thrown error object
* Catches sync and async errors
* Async requires `await` or returned Promise
* Supports nesting

_

## 4. Components

Components are defined using `<template id="...">` tags and instantiated using the `r-` prefix followed by the template's id.

```html
<template id="hello">
  <h2>Hello World!</h2>
</template>

<r-hello></r-hello> <!-- renders: <h2>Hello World!</h2> -->

<!-- same result as above, but using the `wrap` attr -->
<template id="hi" wrap="h2">
  Hello World!
</template>

<r-hi></r-hi> <!-- also renders: <h2>Hello World!</h2> -->

<!-- using a <slot> placeholder -->
<template id="greeting" wrap="h2">
  Hello, I'm <slot></slot>!
</template>

<r-greeting>World</r-greeting> <!-- renders: <h2>Hello, I'm World!</h2> -->
```
- Component tag names follow the same rules as custom elements per HTML Standard §4.13.3.
  - They must contain a hyphen (`-`).
  - The 0th code point must be an ASCII lower alpha (`r` in this case)
  - Must **not** contain any ASCII upper alphas (`A–Z`)
  - Explicit **closing tags** are required.
- The `wrap` attribute can be used to specify the root/wrapper element.
- A `<slot>` placeholder is supported

### Component Props/State – `p:*`, `pr:*` or `ps:*`

```html
<template id="card">
  <div class="card-{{type}}">
    <h1>{{ title }}</h1>
    <slot></slot>
  </div>
</template>

<r-card p:title="{{post.title}}"
        pr:type="wide">
    {{post.content}}
</r-card>
```
- Syntax: `p[r|s]:var-name="{{expression}}"` or `p[r|s]:var-name="value"`
- `camelCase` variable names **MUST** be set via `kebab-case` attributes, e.g. `p:var-name` for `varName`.
- Numeric strings like `p:count="123"` are automatically cast to numbers (same as `p:count="{{123}}"`).
- Both the classic one-way parent → child and two-way child ↔ parent data flows are supported as per table below.

| Variant | Mode | Description |
| ------- | ------- | ----------- |
| `pr:*` | One-way / Read-only | Classic parent → child data flow, but mutations are not allowed from within the component. <br /> Even deep object props are read-only. Example: `pr:title="{{post.title}}"` |
| `p:*` | Two-way or One-way | Simple/single-var expressions like `p:title="{{title}}"` or `p:title="{{post.title}}"` are two-way bound.<br /> Complex expressions like `p:title="{{title + ' ' + subtitle}}"` fallback to read-only mode. |
| `ps:*` | Scoped One-way | Component gets its own **shallow** copy of the data. Because the copy is shallow,<br> object prop mutations will affect the parent. Example: `ps:post="{{post}}"` |

#### Default props (optional)

Component `<template id="...">` definitions can have optional default props, often used as self-documenting code for best practices.
```html
<template id="card"
          pr:type="wide"
          p:title="Card Title">
  <div class="card-{{type}}">
    <h1>{{ title }}</h1>
    <slot></slot>
  </div>
</template>
```

### Component Lifecycle Hooks – `create`/`kill`

Components have two optional lifecycle hooks: `create` and `kill`. The `create` hook runs **before** the component is created, while `kill` runs before it is destroyed.

```html
<template id="card"
          pr:type="wide"
          p:title="Card Title">
  <script>
    /**
     * @param {{
     *  type: string,
     *  title: string,
     *  myFlag?: boolean
     * }} state - holds the values from prop attributes
     * @param {Object} $r - global $r object (see section 5) 
     */
    function create(state, $r) {
        if (state.title) {
            state.title = state.title.toUpperCase();
        }
        // adding props is allowed
        state.myFlag = true;
    }
    /**
     * @param {{
     *  type: string,
     *  title: string,
     *  myFlag?: boolean
     * }} state
     * @param {Object} $r
     */
    function kill(state, $r) {
        // do some cleanup 
        if (state.myFlag) {
            console.log("conditional cleanup");
        }
    }
  </script>      
  <div class="card-{{type}}">
    <h1>{{ title }}</h1>
    <slot></slot>
  </div>
</template>
```

Module scripts (`type="module"`) **must** `export` the hook functions.
```html
<template id="card">
  <script type="module">
    export function create(state, $r) {
      // do some initialization
    }
    export function kill(state, $r) {
      // do some cleanup 
    }
  </script>      
</template>
```
_

## 5. Global `$r` object

`$r` is a **runtime-owned utility and reference container**. Use it to add functions, constants, and references that can be accessed from HTML markup.

Adding functions to `$r` is preferred over adding them to the `state` object. This is the idiomatic way to extend functionality while keeping `state` clean and focused on data only. Component-scoped `$r` properties shadow global `$r` keys. 

#### Extending `$r` at initialization

```js
R(app, state, (state, $r) => {
  $r.log = (...params) => {
      console.log(params)
  }
  $r.math = Math
})
```

Usage example
```html
Random Number: {{$r.math.random()}}
<button on:click="{{ $r.log('hello world') }}">Log</button>
<button on:click="{{ $r.log($r.math.random()) }}">Log</button>
```

#### Extending `$r` in components

```html
<template id="adder">
  <script>
    function create(state, $r){
      $r.add = (a, b) => {
        return a + b
      }
    }
  </script>
  <div>
    Sum: {{$r.add(v, 2)}}
  </div>
</template>

<r-adder pr:v="{{40}}"></r-adder>
```

### Built-in Methods

#### `$r.emit(name, payload, bubbles=false)`

```js
$r.emit('event-name', data, true)
```
- emit an event from component to parent

#### `$r.watch(expr, callback, immediate=true):boolean`

```js
$r.watch("{{someVar}}", v => {
  console.log(v)
})
```
- Use array `{{ [a, b] }}` for watching multiple vars
- Component-scoped watchers auto-cleanup on destroy
- Returns `true` if watch was added, `false` if the expression is invalid or already watched


#### `$r.unwatch(expr, callback):boolean`

```js
const watchRemoved = $r.unwatch("{{someVar}}", someCallback)
```
- Returns `true` if unwatch was successful, `false` if it couldn't find the watch or the watch was already removed


#### `$r.attach(templateId, anchorElement, ?state, readyCallback?):object`

```js
const stateProxy = $r.attach('some-id', document.getElementById('my_anchor'), {data:'abc'});
```
- Mostly used to manage singleton/re-usable elements like popups, dialogs, etc.
- If `state` is null or undefined the last `state` will be used
- The singleton element is attached **after** the anchorElement

#### `$r.detach(templateId):boolean`

```js
const isDetached = $r.detach('some-id');
```
- Detaches (removes) the singleton element from the DOM
- Returns `true` if the element was detached, `false` otherwise
- Singleton elements are cached so attach/detach cycle is relatively fast

#### `$r.updateView($r.viewElement, html, state?, readOnly?, readyCallback?):stateProxy`

```js
const state = $r.updateView($r.myView, 'Hello <em>{{name}}</em>!', {name:'World'});
```
- Used to manage `views`, e.g. `<div view="{{$r.myView}}"></div>`

_

## 6. Advanced

### Hydration – `h:*`

Hydration extracts initial state from pre-rendered HTML and makes it available as reactive state.

```html
<div h:text-content="{{title}}">Welcome to r-js</div>
<div h.num:text-content="{{count}}">42</div>
<div h.bool:text-content="{{isEmpty}}">I have content</div>
```
- Syntax: `h[.num|.bool|.str]:[property]="{{varName}}"`
- Type casting modifiers: `.num` (number), `.bool` (boolean) `.str` (string)
- Default type is string

---

### Shadow DOM – `shadow` 

```html
<r-card shadow></r-card>
<!-- custom shadow host -->
<r-card shadow="article|border:1px solid #ccc"></r-card>
```
- Works on both native elements and components
- Default host: `<div style="display:inline;">` 
- Custom host syntax: `shadow="tag|style"`

---

### Element References - `ref`

```html
<div ref="$r.elm1">Hello World!</div>
<button on:click="{{ $r.elm1.hidden = !$r.elm1.hidden }}">Toggle</button>
```
- Registers element proxy on the global or component's `$r` object
- Syntax: the `$r.` prefix is required, `ref="elm1"` is invalid
- Use `$r.varName.valueOf()` if you need the non-proxied DOM element

---

### Dynamic Views – `view`

```html
<div view="{{$r.currentView}}">Default Data</div>
<button on:click="{{ $r.updateView($r.currentView,'Some <b>HTML</b> and {{someVar}}',{someVar:'CSS'}) }}">Update View</button>
```
- Use `$r.updateView($r.viewElement, html, state?, readOnly?, readyCallback?):stateProxy` to manage views.
- The example above is over-simplified, typical view update flow would involve fetching data (HTML + JS) from a server.

---

### Per Element Lifecycle Hooks — `exec`

```html
<div exec="{{stateVar='div1 initializing'}}"></div>

<!-- after modifier -->
<div exec.after="{{stateVar='div1 is processed'}}"></div>

<!-- async modifier -->
<div exec.async="{{await fn()}}"></div>
```

- `this` refers to the DOM element Proxy
- `after` and `async` modifiers can be combined
- Both `exec` and `exec.after` can be used on the same element
- Advanced: use `this.valueOf()` to access the raw DOM element

---

### Using scoped (`ps:*`) vars with inline `if` and `each` blocks

```html
<div if="{{condition}}" ps:my-var="initial value">
  "myVar" is only available inside of this "if" block: {{myVar}}
</div>
```
- Scoped vars do not affect parent scope.
- Same applies to inline `each` blocks.

---

### Recursive (tree structure) rendering  – `can-recurse`

```html
<div id="app">
  <template id="tree" wrap="div">
    {{item.name}}<br>
    <r-tree if="{{item.children}}"
            each="{{item.children=>item}}"
            can-recurse></r-tree>
  </template>
  
  <r-tree each="{{arr=>item}}"></r-tree>

</div>
<script>
document.addEventListener("DOMContentLoaded", () => {
  R(document.getElementById('app'), {
    arr: [
      {
        name: 'one',
        children: [
          {
            name: 'one.one',
            children: [{ name: 'one.one.1' }]
          },
          {
            name: 'one.two',
            children: [{ name: 'one.two.1' }]
          },
        ]
      }
    ]
  })
})
</script>
```

---

### Path alias / module resolution – `path-alias`

`r-js` supports the `@/` path alias for module resolution. You can use it in `import` statements.

```js
import { something } from '@/file.js'
```

By default, `@/` resolves to `/` (the root directory). However, you can add the `path-alias` attribute to your root element to resolve `@/` to a different directory:

```html
<!-- In this example, all `@/` imports resolve to `/some/folder/` -->
<div id="app" path-alias="/some/folder">
  My App Content
</div>
```

---

### Special Variable Names

Variables whose names start with an underscore (`_`) are non-reactive and excluded from the reactive state
```html
<div each="{{arr.map(_i=>_i+1) => item}}">
```

#### Other special variables recap

| Variable | Scope              | Description       |
| -------- | ------------------ | ----------------- |
| `$evt`   | event listener     | Native event      |
| `$err`   | error boundary     | Error object      |
| `this`   | exec hook          | DOM element proxy |

_

## Security & Responsibility

**r-js performs no sanitization / escaping, untrusted content must not be inserted into executable expressions or HTML rendering paths.**.

You must ensure that:

- expressions are trusted
- `view` HTML is trusted

_

## License & Usage

See `COPYRIGHT.txt` for permitted usage and restrictions.
