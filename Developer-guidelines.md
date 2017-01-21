# General

Use semantic HTML elements where possible. Prefer `<button></button>` over `<div role="button">`</div>`.

Apply aria attributes following these rules: https://github.com/GoogleChrome/accessibility-developer-tools/wiki/Audit-Rules

# Component API

Basically, we are applying those three rules in that specific order of priority:

1. Using the `children` property is the idiomatic way to do composition with React.
2. When we need limited children composition, providing explicit property is making the implementation simpler and more performant. For instance, the `<Tab />` takes an `icon` and a `label` property.
3. API consistency matters.

## Prop naming

TBC

# React

Class vs functional component?

Prefer rendering null over `display: none`. Use this only where an element is expected to be hidden and shown frequently.

# JS

Fat-arrow functions (when?)


