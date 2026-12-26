---
title: Creating a component
description: Build a themeable component on top of your design system with Magnesium, from checked color tokens to one-line variants.
---

# Creating a component

This guide builds a button on top of a small design system: checked tokens, styles that can be overridden, and a variant
in one line.

It is one way to work, not a rule. Magnesium does not impose an architecture: [`emit()`](./mixins#emit) and
[`ref()`](./functions#ref) are enough if global variables are all you need.

## 1. Check your design system tokens

Wrap [`variable()`](./functions#variable) in a small function for each group of tokens:

```scss
@use "sass:map";
@use "@magnesium/theme" with ($prefix: "ds");

$color: (
    "primary": #235081,
    "on-primary": #fff,
    "error": #b3122a
);

@function color($token) {
    @return theme.variable($color, $token, "color", $fallback: true);
}
```

A misspelled token now stops the build:

```scss
color("eror")
// → @error "Unknown token: 'eror'. Available tokens: 'primary, on-primary, error'"
```

With `map.get($color, "eror")`, Sass would return `null` and drop the declaration without a word.

## 2. Style the component

Declare the component tokens, then turn them into references with [`refs()`](./functions#refs). Each one becomes a custom
property that can be overridden, with its value as fallback.

::: code-group
```scss
$tokens: (
    "container-color": color("primary"),
    "text-color": color("on-primary"),
    "height": 40px
);

$button: theme.refs($tokens, "button");

.button {
    background: map.get($button, "container-color");
    color: map.get($button, "text-color");
    height: map.get($button, "height");
}
```

```css
.button {
    background: var(--ds-button-container-color, var(--ds-color-primary, #235081));
    color: var(--ds-button-text-color, var(--ds-color-on-primary, #fff));
    height: var(--ds-button-height, 40px);
}
```
:::

The component works on its own: nothing has to be emitted first, since every reference carries its value.

## 3. Add a variant

A variant only overrides tokens. [`theme()`](./mixins#theme) checks them against the component tokens, then emits them:

::: code-group
```scss
@mixin theme($overrides) {
    @include theme.theme($tokens, $overrides, "button");
}

.button--danger {
    @include theme(("container-color": color("error")));
}
```

```css
.button--danger {
    --ds-button-container-color: var(--ds-color-error, #b3122a);
}
```
:::

The same mixin lets another component adapt the button, without touching its styles.

## 4. Theme the whole design system

Emit the design system tokens to change them everywhere at once, for example in a dark scheme:

::: code-group
```scss
$color-dark: (
    "primary": #9cc7f5,
    "on-primary": #0b2137
);

:root {
    @include theme.emit($color, "color");

    @include theme.scheme("dark") {
        @include theme.theme($color, $color-dark, "color");
    }
}
```

```css
:root {
    --ds-color-primary: #235081;
    --ds-color-on-primary: #fff;
    --ds-color-error: #b3122a;
}
@media (prefers-color-scheme: dark) {
    :root {
        --ds-color-primary: #9cc7f5;
        --ds-color-on-primary: #0b2137;
    }
}
```
:::

See [Dark mode](./patterns#dark-mode) to let users pick the scheme themselves.
