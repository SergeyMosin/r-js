---
name: r-js
description: Build, explain, debug, and review applications using r-js, a state-first, no-build JavaScript mini framework that binds plain JavaScript state to HTML. Use when authoring r-js markup, directives, components, reactive state, lifecycle hooks, or `$r` utilities, and when adapting existing HTML/JavaScript to r-js.
---

# r-js development

Use this skill when working on an application that uses **r-js**.

## Operating principles

- Treat HTML as the application template and API. Do not introduce JSX, a virtual DOM, a compiler, or a build step unless the user explicitly asks for an unrelated toolchain.
- Treat the plain JavaScript state object as the source of truth. Initialize an application with `R(rootElement, initialState, optionalCreateFn)`.
- Prefer direct, explicit bindings in markup over hidden abstractions.
- Keep solutions small and predictable. Avoid adding dependencies or framework-like layers that r-js does not require.
- Use ordinary JavaScript in `{{ expression }}` bindings. Remember that expressions execute as JavaScript.
- Do not assume behavior that is not documented in the supplied references. If an API detail is unclear or references disagree, call out the uncertainty and ask for or inspect the implementation rather than inventing semantics.


## NPM Installation Instruction (if requested by the user)

1. **Check existing installation:** Inspect `package.json` to see if `@rjs-dev/core` is already listed under `dependencies`. If present, skip installation.
2. **Detect package manager:** Check the project root lockfile (`pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, or `package-lock.json`) and run the matching non-interactive install command:
   * **npm:** `npm i @rjs-dev/core`
   * **pnpm:** `pnpm add @rjs-dev/core`
   * **yarn:** `yarn add @rjs-dev/core`
   * **bun:** `bun add @rjs-dev/core`

## Reference workflow

Read the relevant reference before writing or changing framework-specific code:

| Task | Reference |
|---|---|
| Quick Reference to the API | [reference.md](references/reference.md) |
| Detailed Documentation | [documentation.md](references/documentation.md) |
| Quick Start Guide | [quick-start.md](references/quick-start.md) |
| TypeScript declaration file | [r.d.ts](references/r.d.ts) |

Use the Quick Reference to the API as the first stop for exact syntax and API contracts. Use the detailed Documentation for examples and usage context. 

## Strict Syntax Guardrails (Avoid Common Mistakes)
When generating `r-js` code, adhere strictly to these rules instead of guessing syntax from Vue, Alpine, or React:

- **Kebab-Case Attributes for CamelCase State:** Always convert `camelCase` variable/property names to `kebab-case` in HTML attributes (e.g., `p:user-name="{{userName}}"`, `set:scroll-top="{{scrollTop}}"`).
- **Adjacent Conditional Siblings:** Elements using `elif="{{...}}"` and `else` **must** immediately follow the preceding `if` or `elif` element as next-element siblings.
- **Component Definitions:** Define components with `<template id="my-comp">` and instantiate them as `<r-my-comp></r-my-comp>` (lowercase, hyphenated, explicit closing tag required).
- **Defer Browser-Evaluated Attributes:** Prefix `src` or `style` with a colon (`:src="{{imgUrl}}"`, `:style="color: {{c}}"`) so the browser does not make invalid network requests or throw CSS parse warnings before `r-js` evaluates them.
- **Security:** `r-js` does **not** sanitize or escape HTML. Never pass untrusted user input into expressions or `$r.updateView(...)` HTML strings.


## `$r` utilities

- Extend the global `$r` from the `R(..., createFn)` initialization callback.
- Components receive scoped `$r` objects.
- Consult the reference before using `$r.emit`, `$r.watch`, `$r.unwatch`, `$r.attach`, `$r.detach`, or `$r.updateView`; preserve the documented signatures and cleanup behavior.
- Do not assume undocumented built-in methods or global extension points.

## Security requirements

Treat these as important constraints in every implementation and code review:

- r-js does not escape or sanitize expressions or HTML.
- `{{ expression }}` executes JavaScript.
- HTML supplied to `view` elements must be trusted.
- Never place untrusted user-controlled content into executable expressions or trusted-HTML rendering paths.
- Do not describe r-js as providing automatic HTML sanitization or XSS protection.

## Implementation and review checklist

Before delivering code:

1. Confirm the code uses r-js rather than accidentally introducing another framework's conventions.
2. Verify every directive and modifier against the API Reference.
3. Check expression variable names, especially underscore-prefixed callback/local variables.
4. Check whether a component prop is intended to be read-only (`pr:*`) or read-write (`p:*`).
5. Check lifecycle cleanup and watcher cleanup where applicable.
6. Check conditional sibling ordering and list-rendering syntax.
7. Keep the solution dependency-free unless the task requires otherwise.
8. State any behavior that is not established by the supplied documentation as an assumption, not a fact.

## Scope boundaries

This skill describes the public usage documented in the supplied r-js README, API Reference, and Documentation. It does not authorize recreating the framework internals, deriving undocumented implementation mechanisms, or claiming support for features not covered by those sources. For licensing and usage restrictions, consult the project's `COPYRIGHT.txt`; the supplied README and API Reference direct users there for the full terms.

## Runnable examples

Runnable, one-file-per-topic examples are in [examples/](examples/). Each HTML file is intended to be opened from a local project setup with the r-js distribution available at the path shown in its script tag.

## Developer Experience
- Vite Plugin [@rjs-dev/vite-plugin](https://www.npmjs.com/package/@rjs-dev/vite-plugin) ([GitHub Repo](https://github.com/SergeyMosin/r-js-vite-plugin))
- Project Initializer [@rjs-dev/create](https://www.npmjs.com/package/@rjs-dev/create) ([GitHub Repo](https://github.com/SergeyMosin/r-js-create))
