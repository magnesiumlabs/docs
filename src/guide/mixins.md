---
title: Mixins
description: API reference for Magnesium's Sass mixins to emit, validate, and scope design tokens as CSS custom properties with cascade-layer support.
---

# Mixins

## `emit()`

```scss
@mixin emit($tokens, $namespace: null, $include: null, $exclude: null, $layer: null)
```

Emits CSS custom property declarations from a tokens map. Nested maps are flattened recursively.

::: info Null vs falsy
`null` values are **silently skipped**: no custom property is emitted. Falsy values such as `0`, `0px` or `false` are emitted as they are, since they are valid CSS values.
:::

### Parameters

| Parameter    | Type     | Description                                             | Default |
|--------------|----------|---------------------------------------------------------|---------|
| `$tokens`    | `map`    | The tokens map.                                         | —       |
| `$namespace` | `string` | Namespace to prepend (without prefix).                  | `null`  |
| `$include`   | `list`   | List of top-level keys to emit. All others are skipped. | `null`  |
| `$exclude`   | `list`   | List of top-level keys to skip.                         | `null`  |
| `$layer`     | `string` | CSS cascade layer name. Wraps output in `@layer`.       | `null`  |

`$include` and `$exclude` match top-level keys only: a nested map is kept or dropped as a whole, and the keys inside it
cannot be filtered.

### Usage

::: code-group
```scss
@use "@magnesium/theme";

$tokens: (
    "text-color": darkcyan,
    "font-size": 1rem
);

:root {
    @include theme.emit($tokens, "button");
}
```

```css
:root {
    --mg-button-text-color: darkcyan;
    --mg-button-font-size: 1rem;
}
```
:::

### With `$include` / `$exclude`

::: code-group
```scss
:root {
    @include theme.emit($tokens, "button", $include: ("text-color"));
}
```

```css
:root {
    --mg-button-text-color: darkcyan;
}
```
:::

When both are provided, `$exclude` applies on top of `$include`: a key must be in `$include` **and** not in `$exclude` to be emitted:

::: code-group
```scss
:root {
    @include theme.emit((
        "primary": blue,
        "secondary": coral,
        "accent": gold,
        "muted": gray
    ), "color", $include: ("primary", "accent", "muted"), $exclude: ("muted",));
}
```

```css
:root {
    --mg-color-primary: blue;
    --mg-color-accent: gold;
    /* "muted" is excluded despite being in $include */
}
```
:::

### With `$layer`

::: code-group
```scss
:root {
    @include theme.emit($tokens, "button", $layer: "tokens");
}
```

```css
@layer tokens {
    :root {
        --mg-button-text-color: darkcyan;
        --mg-button-font-size: 1rem;
    }
}
```
:::

### With nested maps

::: code-group
```scss
$tokens: (
    "padding": (
        "top": 12px,
        "bottom": 8px
    )
);

:root {
    @include theme.emit($tokens, "button");
}
```

```css
:root {
    --mg-button-padding-top: 12px;
    --mg-button-padding-bottom: 8px;
}
```
:::

---

## `theme()`

```scss
@mixin theme($refs, $tokens, $namespace: null, $include: null, $exclude: null, $layer: null)
```

Validates user-provided tokens against a reference schema, then emits the custom property declarations in one call. Throws `@error` on unknown tokens. `$include`, `$exclude` and `$layer` behave exactly as in [`emit()`](#emit).

### Parameters

| Parameter    | Type          | Description                                              | Default |
|--------------|---------------|----------------------------------------------------------|---------|
| `$refs`      | `map \| list` | Reference schema: a map or list of supported token keys. | —       |
| `$tokens`    | `map`         | The user-provided tokens map.                            | —       |
| `$namespace` | `string`      | Namespace to prepend (without prefix).                   | `null`  |
| `$include`   | `list`        | List of top-level keys to emit.                          | `null`  |
| `$exclude`   | `list`        | List of top-level keys to skip.                          | `null`  |
| `$layer`     | `string`      | CSS cascade layer name. Wraps output in `@layer`.        | `null`  |

### Usage

::: code-group
```scss
@use "@magnesium/theme";

$refs: (
    "text-color": darkcyan,
    "font-size": 1rem
);

.foo {
    @include theme.theme($refs, ("text-color": darkorange), "button");
}
```

```css
.foo {
    --mg-button-text-color: darkorange;
}
```
:::

### With `$layer`

::: code-group
```scss
:root {
    @include theme.theme($refs, ("text-color": darkorange), "button", $layer: "tokens");
}
```

```css
@layer tokens {
    :root {
        --mg-button-text-color: darkorange;
    }
}
```
:::

---

## `scheme()`

```scss
@mixin scheme($scheme: "light", $selector: null, $layer: null)
```

Scopes content to a color scheme. Without `$selector`, wraps in a `@media (prefers-color-scheme)` query. With `$selector`, wraps in a selector rule instead. With `$layer`, wraps the whole output in a named cascade layer.

### Parameters

| Parameter   | Type     | Description                                                              | Default   |
|-------------|----------|--------------------------------------------------------------------------|-----------|
| `$scheme`   | `string` | The color scheme: `"light"` or `"dark"`.                                 | `"light"` |
| `$selector` | `string` | A CSS selector to scope content. Bypasses the media query when provided. | `null`    |
| `$layer`    | `string` | CSS cascade layer name. Wraps the whole output in `@layer`.              | `null`    |

### Usage

::: code-group
```scss
@use "@magnesium/theme";

@include theme.scheme("dark") {
    :root {
        --mg-color-primary: darkorange;
    }
}
```

```css
@media (prefers-color-scheme: dark) {
    :root {
        --mg-color-primary: darkorange;
    }
}
```
:::

### With `$selector`

::: code-group
```scss
@include theme.scheme("dark", $selector: "[data-theme='dark']") {
    --mg-color-primary: darkorange;
}
```

```css
[data-theme=dark] {
    --mg-color-primary: darkorange;
}
```
:::

### With `$layer`

`$layer` wraps the whole output, media query or selector, in a named layer, so light and dark declarations share the same cascade layer.

::: code-group
```scss
@include theme.scheme("dark", $layer: "tokens") {
    :root {
        --mg-color-primary: darkorange;
    }
}
```

```css
@layer tokens {
    @media (prefers-color-scheme: dark) {
        :root {
            --mg-color-primary: darkorange;
        }
    }
}
```
:::
