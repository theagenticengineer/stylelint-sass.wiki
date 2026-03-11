<!-- markdownlint-disable MD024 -->

# sass/dimension-no-non-numeric-values

Disallow constructing dimension values by concatenating a number with a
unit string (e.g., `$n + "px"`). String concatenation produces a value
that looks like a dimension but is actually a string and cannot be used
in Sass math operations. Use multiplication by a unit literal
(`$n * 1px`) instead for type-safe dimensions.

**Default**: `true`
**Fixable**: No

---

## BAD: String concatenation with addition produces a string, not a number

```sass
.box
  width: $n + "px"
```

## BAD: Interpolation to build a dimension — result is a string

```sass
.container
  max-width: #{$column-count * 80}px
```

## BAD: String concatenation with em unit

```sass
.heading
  font-size: $scale-factor + "em"
```

## BAD: String concatenation with rem unit

```sass
.body
  margin-top: $spacing-value + "rem"
```

## BAD: Interpolation with percentage unit

```sass
.progress
  width: #{$ratio * 100}%
```

## BAD: Inside a mixin argument

```sass
=responsive-width($count)
  width: #{$count * 120}px

.sidebar
  +responsive-width(3)
```

## BAD: Inside a function return value

```sass
@use "sass:math"

@function to-rem($px)
  @return math.div($px, 16) + "rem"
```

## GOOD: Multiplication by a unit literal — produces a real dimension

```sass
.box
  width: $n * 1px
```

## GOOD: Division then multiplication by unit

```sass
@use "sass:math"

.body
  font-size: math.div($base-size, 16) * 1rem
```

## GOOD: Multiplication with em

```sass
.heading
  font-size: $scale-factor * 1em
```

## GOOD: Multiplication with percentage

```sass
.progress
  width: $ratio * 100%
```

## GOOD: Plain string concatenation that is NOT a dimension

```sass
.greeting
  content: "hello" + " world"
```

## GOOD: Direct assignment of a dimension literal

```sass
$padding: 16px
$gutter: 1.5rem

.card
  padding: $padding
  margin-bottom: $gutter
```

## GOOD: Arithmetic between two dimensioned values is fine

```sass
.wrapper
  width: $total-width - $sidebar-width
  padding: $base-padding + 4px
```

## GOOD: Interpolation in selectors or property names is fine

```sass
.col-#{$i}
  flex: 0 0 $i * 1%
```
