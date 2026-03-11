<!-- markdownlint-disable MD024 -->

# sass/no-duplicate-load-rules

Disallow duplicate `@use`, `@forward`, or `@import` statements that load
the same module. Duplicate loads are wasteful and can cause confusion
about where members come from.

**Default**: `true`
**Fixable**: No

---

## BAD: Duplicate @use of the same module

```sass
@use "variables"
@use "mixins"
@use "variables"
```

## BAD: Duplicate @forward of the same module

```sass
@forward "colors"
@forward "typography"
@forward "colors"
```

## BAD: Duplicate @import of the same file

```sass
@import "legacy/helpers"
@import "legacy/grid"
@import "legacy/helpers"
```

## BAD: Same module with different aliases is still a duplicate load

```sass
@use "colors" as c
@use "colors" as clr
```

## BAD: Same module with and without file extension

```sass
@use "variables"
@use "variables.sass"
```

## BAD: Duplicate built-in module load

```sass
@use "sass:math"
@use "sass:color"
@use "sass:math"
```

## GOOD: Different modules loaded once each

```sass
@use "sass:math"
@use "sass:color"
@use "variables"
@use "mixins"
```

## GOOD: @use and @forward of the same module — different purposes

```sass
@use "colors" as c
@forward "colors"
```

## GOOD: Same filename in different directories — distinct modules

```sass
@use "base/reset"
@use "utils/reset"
```

## GOOD: Multiple distinct @use statements

```sass
@use "sass:math"
@use "variables" as vars
@use "mixins" as mx
@use "config"
```

## GOOD: @use with with() configuration

```sass
@use "config" with ($primary: #036, $border-radius: 4px)
```
