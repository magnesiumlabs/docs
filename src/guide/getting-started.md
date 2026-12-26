---
title: Getting Started
description: Install Magnesium and emit your first design tokens as CSS custom properties in a few lines of Sass. Requires Node.js 22+ and Dart Sass 1.104.1+.
---

# Getting Started

## Requirements

| Dependency                            | Version    |
|---------------------------------------|------------|
| Node.js                               | `>= 22`    |
| Dart Sass (`sass` or `sass-embedded`) | `^1.104.1` |

## Browser support

Magnesium outputs plain CSS custom properties, supported by every modern browser. The optional `$layer` parameter relies on [cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer): Chrome and Edge 99, Firefox 97, Safari 15.4 and later.

## Installation

::: code-group
```sh [npm]
npm install @magnesium/theme
```

```sh [yarn]
yarn add @magnesium/theme
```

```sh [pnpm]
pnpm add @magnesium/theme
```
:::

## Usage

::: code-group
```scss
@use "@magnesium/theme" with ($prefix: "ds");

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
    --ds-button-text-color: darkcyan;
    --ds-button-font-size: 1rem;
}
```
:::

## Load path

Dart Sass does not look inside `node_modules` on its own. Add it to the load path, on the command line or in the
JavaScript API:

::: code-group
```sh [CLI]
sass --load-path=node_modules src/styles.scss dist/styles.css
```

```js [JavaScript API]
import * as sass from 'sass';

const { css } = sass.compile('src/styles.scss', { loadPaths: ['node_modules'] });
```
:::

Without it, compilation fails with `Can't find stylesheet to import`. See [Troubleshooting](./troubleshooting).

::: info `pkg:` URLs do not replace the load path
Sass's Node.js package importer (`--pkg-importer=node`, or `NodePackageImporter` in the JavaScript API) can load
`@use "pkg:@magnesium/theme"`, but Magnesium itself loads its `@unsass/*` dependencies by bare package name. Those
still need `node_modules` on the load path, so keep it there either way.
:::

## Playground

Try it live on StackBlitz:

[Open in StackBlitz](https://stackblitz.com/~/github.com/magnesiumlabs/magnesium)

## Next step

Build a themeable button on top of a small design system: [Creating a component](./creating-a-component).

## Coming from v4?

See the [migration guide](./migration) for a complete mapping of the old API to v5.
