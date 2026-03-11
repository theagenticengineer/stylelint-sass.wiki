<!-- markdownlint-disable MD024 -->

# sass/at-use-no-unnamespaced

Disallow `@use` with `as *` (unnamespaced). Unnamespaced `@use` dumps
all members into the current scope, defeating the purpose of the module
system and risking name collisions — the same problem `@import` had.

**Default**: `true`
**Fixable**: No

---

## BAD: @use with as * dumps everything into global scope

```sass
@use "variables" as *
```

## BAD: @use built-in module with as *

```sass
@use "sass:math" as *
```

## BAD: @use with config and as *

```sass
@use "config" as * with ($primary: #036)
```

## GOOD: @use with default namespace

```sass
@use "variables"

.link
  color: variables.$primary
```

## GOOD: @use with explicit short namespace

```sass
@use "variables" as vars

.link
  color: vars.$primary
```

## GOOD: @use built-in with default namespace

```sass
@use "sass:math"

.half
  width: math.div($width, 2)
```

## GOOD: @use with explicit namespace for built-in

```sass
@use "sass:color" as c

.link
  &:hover
    color: c.adjust($primary, $lightness: -10%)
```

## GOOD: @forward with as * IS allowed (re-exporting is different)

```sass
@forward "tokens" as *
```

## GOOD: Multiple namespaced @use

```sass
@use "sass:math"
@use "sass:color"
@use "sass:map"
@use "variables" as vars
@use "mixins" as mx
```
