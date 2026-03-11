<!-- markdownlint-disable MD024 -->

# sass/no-global-function-names

Disallow use of global Sass function names that have been moved to
built-in modules. Since Dart Sass 1.80, `@import` is deprecated and
functions should be accessed via `@use "sass:*"` namespaced modules.

**Default**: `true`
**Fixable**: No

---

## BAD: Global adjust-color — should use color.adjust()

```sass
.link
  color: adjust-color($primary, $lightness: -10%)
```

## BAD: Global darken — should use color.adjust()

```sass
.btn
  background: darken($primary, 10%)
```

## BAD: Global lighten — should use color.adjust()

```sass
.surface
  background: lighten($gray, 20%)
```

## BAD: Global mix — should use color.mix()

```sass
.blend
  color: mix($black, $primary, 50%)
```

## BAD: Global map-get — should use map.get()

```sass
.theme
  color: map-get($colors, primary)
```

## BAD: Global str-index — should use string.index()

```sass
$pos: str-index("helvetica", "vet")
```

## BAD: Global unitless — should use math.is-unitless()

```sass
@function to-rem($val)
  @if unitless($val)
    @return $val * 1px
  @return $val
```

## BAD: Global percentage — should use math.percentage()

```sass
.col-half
  width: percentage(0.5)
```

## GOOD: Namespaced color functions

```sass
@use "sass:color"

.link
  color: color.adjust($primary, $lightness: -10%)
```

## GOOD: Namespaced math functions

```sass
@use "sass:math"

@function to-rem($px)
  @return math.div($px, 16) * 1rem
```

## GOOD: Namespaced map functions

```sass
@use "sass:map"

.theme
  color: map.get($colors, primary)
```

## GOOD: Namespaced list functions

```sass
@use "sass:list"

$first: list.nth($items, 1)
```

## GOOD: User-defined global functions are fine

```sass
@function spacing($multiplier)
  @return $multiplier * 8px

.box
  padding: spacing(2)
```
