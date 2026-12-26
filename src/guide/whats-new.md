---
title: What's New in v5
description: "Highlights of the Magnesium v5 rewrite: a fully stateless, explicit API with the new theme() mixin to validate and emit tokens in one call."
---

# What's New in v5

v5 is a full API rewrite focused on making every call stateless and explicit. Here are the highlights.

## Since 5.4

- **`$media` on `scheme()`**: follow the system preference and let a toggle force the scheme, in one call. See [`scheme()`](./mixins#with-selector-and-media).
- **Dotted paths in `$include` and `$exclude`**: `"padding.top"` reaches a single nested key. See [`emit()`](./mixins#with-nested-maps).
- **More errors at compile time**: `validation()` and `theme()` check nested tokens, `variable()` rejects a nested map, and `emit()` rejects anything that is not a map. See [Troubleshooting](./troubleshooting).
- **Whole v5 API in the compat layer**, with a configurable prefix. See [Migrating from v4](./migration#compat-layer).

## New: `theme()` mixin

Validates tokens against a reference schema and emits custom properties in a single call — no need to call `validation()` then `emit()` separately.

::: code-group
```scss
@use "@magnesium/theme";

$refs: (
    "text-color": darkcyan,
    "font-size": 1rem
);

.button {
    @include theme.theme($refs, ("text-color": darkorange), "button");
}
```

```css
.button {
    --mg-button-text-color: darkorange;
}
```
:::

## New: `ref()` function

Returns a `var()` reference for a token by name, using the configured prefix. Useful for aliasing tokens across namespaces without hardcoding the prefix.

```scss
.button {
    background: theme.ref("sys-primary");
    // → var(--mg-sys-primary)
}
```

## New: `$layer` on `emit()` and `theme()`

Wrap any token emission in a named CSS cascade layer with the `$layer` parameter. See [`emit()`](./mixins#emit).

## New: `$selector` and `$layer` on `scheme()`

Scope a color scheme to an explicit CSS selector instead of a `@media` query — useful for user-controlled theme switching — and wrap it in a named cascade layer so light and dark declarations share the same layer. See [`scheme()`](./mixins#scheme).

## New: `$namespace` replaces `$prefix` / `$component`

All functions and mixins now use a consistent `$namespace` parameter (without the global prefix) instead of the previous `$prefix` or `$component` names.

## Compat layer

The v4 core API is still available through the compatibility layer during migration; the removed sub-modules are not.
See the [migration guide](./migration).
