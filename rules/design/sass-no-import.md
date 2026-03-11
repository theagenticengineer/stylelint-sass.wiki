<!-- markdownlint-disable MD024 -->

# sass/no-import

Disallow `@import`. The Sass team deprecated `@import` in Dart Sass 1.80
in favor of `@use` and `@forward`. Using `@import` causes global namespace
pollution and makes dependency tracking impossible.

**Default**: `true`
**Fixable**: No

---

## BAD: Single @import

```sass
@import "variables"
```

## BAD: @import with path

```sass
@import "utils/mixins"
```

## BAD: @import with extension

```sass
@import "theme.sass"
```

## BAD: Multiple imports on separate lines

```sass
@import "variables"
@import "mixins"
@import "base"
```

## BAD: @import with url()

```sass
@import url("https://fonts.googleapis.com/css?family=Roboto")
```

## GOOD: @use replaces @import

```sass
@use "variables"
```

## GOOD: @use with namespace

```sass
@use "utils/mixins" as mx
```

## GOOD: @forward for re-exporting

```sass
@forward "theme"
```

## GOOD: @use with configuration

```sass
@use "config" with ($primary: #036, $border-radius: 4px)
```

## GOOD: Multiple @use statements

```sass
@use "sass:math"
@use "sass:color"
@use "variables" as vars
```
