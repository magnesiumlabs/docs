---
title: Troubleshooting
description: Fix common Magnesium compile errors, from unresolved imports and double configuration to unknown tokens and invalid color schemes.
---

# Troubleshooting

The error messages below are the ones Sass reports when compiling with `@magnesium/theme` 5.

## Can't find stylesheet to import

```
Error: Can't find stylesheet to import.
  @use "@magnesium/theme";
```

Sass does not resolve packages from `node_modules` by default. Add it to the load path: `--load-path=node_modules` on the command line, `loadPaths: ['node_modules']` in the JavaScript API. The `pkg:` importer alone is not enough, because Magnesium loads its own `@unsass/*` dependencies by bare name. See [Load path](./getting-started#load-path).

## This module was already loaded

```
Error: This module was already loaded, so it can't be configured using "with".
```

`$prefix` can only be configured once, at the compilation entry point. Remove `with (...)` from every other `@use "@magnesium/theme"`: they inherit the prefix on their own. If a dependency configures the module itself, use the [compat layer](./migration#compat-layer). See [Configuration](./configuration).

## Declarations may only be used within style rules

`emit()` outputs declarations, so it must be included inside a selector. With `$layer`, the message is `emit() outputs declarations: include it inside a style rule, such as :root.`

```scss
// ✗ Error
@include theme.emit($tokens, "button");

// ✓
:root {
    @include theme.emit($tokens, "button");
}
```

## Unknown token

```
Error: "Unknown token: 'b'. Available tokens: 'a'"
```

Raised by [`variable()`](./functions#variable) when the key is not in the tokens map you passed, and by [`theme()`](./mixins#theme) and [`validation()`](./functions#validation) when a key is missing from the reference schema. Fix the typo, or add the key to the map.

For a nested key, the message names its parent: `Unknown token: 'topp' in 'padding'`. Up to 5.4.1, `theme()` and `validation()` worded it `Unsupported token`.

## Token is a nested map

```
Error: "Token 'padding' is a nested map. variable() only supports top-level, non-map tokens."
```

[`variable()`](./functions#variable) reads one value. Use [`refs()`](./functions#refs) for the whole map, or give `variable()` the nested map with its own namespace:

```scss
theme.variable(map.get($tokens, "padding"), "top", "button-padding")
```

## emit() expects a map of tokens

```
Error: "emit() expects a map of tokens, got '"primary"'."
```

The value is not a map, often because the parentheses hold a value without its key. Write `("primary": #0071d7)`.

## Invalid color scheme

```
Error: "Invalid color scheme 'blue'. Choose one of 'light, dark'."
```

[`scheme()`](./mixins#scheme) only accepts `"light"` or `"dark"`. For any other theme, emit the tokens in a plain selector rule such as `[data-theme='brand'] { … }` instead of `scheme()`.

## A token is not emitted

`null` values are skipped on purpose: check that the value is not a `map.get()` on a missing key. `$include` and `$exclude` ignore unknown keys, so a typo there drops or keeps the wrong token without an error. Use a dotted path such as `"padding.top"` for a nested key. See [`emit()`](./mixins#emit).
