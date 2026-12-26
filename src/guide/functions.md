---
title: Functions
description: API reference for Magnesium's Sass functions for building prefixed names and referencing design tokens as var() expressions.
---

# Functions

## Choosing a function

Three functions return `var()` references. They differ by what you give them, and by what they check:

| You have                        | Use                       | A misspelled token                       |
|---------------------------------|---------------------------|------------------------------------------|
| The tokens map, for one token   | [`variable()`](#variable) | Stops the build                          |
| The tokens map, for every token | [`refs()`](#refs)         | Not checked: `map.get()` returns `null`  |
| Only the token name             | [`ref()`](#ref)           | Not checked: the variable does not exist |

Prefer `variable()` whenever the map is within reach. Keep `ref()` for custom properties declared elsewhere: another
package, a stylesheet or JavaScript. [Creating a component](./creating-a-component) shows them working together.

---

## `name()`

```scss
@function name($name...)
```

Builds a hyphenated, prefixed string from one or more parts. `null` parts are skipped. Returns a plain string, not a CSS variable: use [`ref()`](#ref) when you need a `var()` expression.

### Parameters

| Parameter | Type     | Description             | Default |
|-----------|----------|-------------------------|---------|
| `$name`   | `string` | One or more name parts. | —       |

### Returns

`string`: the parts joined with hyphens, behind the configured prefix.

### Usage

```scss
@use "@magnesium/theme";

theme.name("button", "text-color") // → "mg-button-text-color"
theme.name(null, "button")         // → "mg-button"
```

::: tip `name()` vs `ref()`
Use `name()` when you need the raw string to build a custom property name programmatically. Use `ref()` when you need a ready-to-use `var(--mg-...)` expression as a CSS value.
:::

---

## `ref()`

```scss
@function ref($token)
```

Returns a `var()` expression for a token name, using the configured prefix. Use it to reference a token across namespaces without hardcoding the prefix.

::: warning The name is not checked
`ref()` has no map to compare with, so a typo compiles to a variable that does not exist. Use [`variable()`](#variable) when you have the map.
:::

### Parameters

| Parameter | Type     | Description                                           | Default |
|-----------|----------|-------------------------------------------------------|---------|
| `$token`  | `string` | The token name, namespace included (`"sys-primary"`). | —       |

### Returns

`var()`: a reference to the prefixed custom property, without fallback.

### Usage

::: code-group
```scss
@use "@magnesium/theme";

.foo {
    color: theme.ref("sys-primary");
}
```

```css
.foo {
    color: var(--mg-sys-primary);
}
```
:::

---

## `refs()`

```scss
@function refs($tokens, $namespace: null)
```

Transforms a tokens map into `var()` references with fallback values. `null` values are kept as they are.

### Parameters

| Parameter    | Type     | Description                            | Default |
|--------------|----------|----------------------------------------|---------|
| `$tokens`    | `map`    | The tokens map.                        | —       |
| `$namespace` | `string` | Namespace to prepend (without prefix). | `null`  |

### Returns

`map`: the same structure as `$tokens`, each value replaced by `var(--<name>, <value>)`.

### Usage

```scss
@use "@magnesium/theme";

$tokens: (
    "text-color": darkcyan,
    "font-size": 1rem
);

$refs: theme.refs($tokens, "button");
// →
// (
//   "text-color": var(--mg-button-text-color, darkcyan),
//   "font-size": var(--mg-button-font-size, 1rem)
// )
```

### With nested maps

The Sass structure is kept: nested maps stay nested, and their keys are joined in the custom property name.

```scss
$tokens: (
    "padding": (
        "top": 12px
    )
);

$refs: theme.refs($tokens, "button");
// → "padding": ("top": var(--mg-button-padding-top, 12px))
```

---

## `validation()`

```scss
@function validation($refs, $tokens)
```

Validates user-provided tokens against a reference schema. Throws `@error` with the list of available tokens if an unknown key is found.

### Parameters

| Parameter | Type          | Description                                  | Default |
|-----------|---------------|----------------------------------------------|---------|
| `$refs`   | `map \| list` | The reference schema: a map or list of keys. | —       |
| `$tokens` | `map`         | The user-provided tokens map to validate.    | —       |

### Returns

`map`: `$tokens`, unchanged.

### Usage

```scss
@use "@magnesium/theme";

$refs: (
    "text-color": darkcyan,
    "font-size": 1rem
);

$tokens: (
    "text-color": darkorange
);

$validated: theme.validation($refs, $tokens);
// → returns $tokens unchanged
```

### With a list

A list of keys can replace the map as `$refs`:

```scss
$refs: ("text-color", "font-size");
```

### Errors

Passing an unknown token key throws a compile-time error:

```scss
$tokens: (
    "unknown-token": red
);

$validated: theme.validation($refs, $tokens);
// → @error "Unknown token: 'unknown-token'. Available tokens: 'text-color, font-size'"
```

---

## `variable()`

```scss
@function variable($tokens, $token, $namespace: null, $fallback: false)
```

Returns a `var()` expression for a single token key. Throws `@error` if the token is not in the map, or if its value is a nested map.

### Parameters

| Parameter    | Type     | Description                              | Default |
|--------------|----------|------------------------------------------|---------|
| `$tokens`    | `map`    | The tokens map.                          | —       |
| `$token`     | `string` | The token key to look up.                | —       |
| `$namespace` | `string` | Namespace to prepend (without prefix).   | `null`  |
| `$fallback`  | `bool`   | Include the token value as CSS fallback. | `false` |

### Returns

`var()`: a reference to the token's custom property, with its value as fallback when `$fallback` is `true`.

### Usage

::: code-group
```scss
@use "@magnesium/theme";

$tokens: (
    "text-color": darkcyan
);

.foo {
    color: theme.variable($tokens, "text-color", "button");
}
```

```css
.foo {
    color: var(--mg-button-text-color);
}
```
:::

### With `$fallback`

::: code-group
```scss
.foo {
    color: theme.variable($tokens, "text-color", "button", $fallback: true);
}
```

```css
.foo {
    color: var(--mg-button-text-color, darkcyan);
}
```
:::

### Without `$namespace`

::: code-group
```scss
.foo {
    color: theme.variable($tokens, "text-color");
}
```

```css
.foo {
    color: var(--mg-text-color);
}
```
:::
