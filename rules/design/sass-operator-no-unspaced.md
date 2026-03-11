<!-- markdownlint-disable MD024 -->

# sass/operator-no-unspaced

Require spaces around math and comparison operators (`+`, `-`, `*`, `/`,
`%`, `==`, `!=`, `<`, `>`, `<=`, `>=`). Unspaced operators hurt
readability and can be ambiguous (e.g., `$a-$b` could be a subtraction
or a variable name).

**Default**: `true`
**Fixable**: Yes (insert spaces around operators)

---

## BAD: Unspaced addition

```sass
.box
  width: $a+$b
```

## BAD: Unspaced subtraction

```sass
.box
  width: $total-$padding
```

## BAD: Unspaced multiplication

```sass
.grid
  width: $columns*$col-width
```

## BAD: Unspaced division (math.div not needed for check)

```sass
.half
  width: $width/2
```

## BAD: Unspaced modulo

```sass
.alt-row
  @if $index%2==0
    background: $gray
```

## BAD: Unspaced comparison

```sass
@if $size>10
  font-size: 14px
```

## BAD: Unspaced equality

```sass
@if $theme=="dark"
  background: #111
```

## BAD: Partially spaced

```sass
.box
  margin: $a +$b
```

## GOOD: Spaced addition

```sass
.box
  width: $a + $b
```

## GOOD: Spaced subtraction

```sass
.box
  width: $total - $padding
```

## GOOD: Spaced multiplication

```sass
.grid
  width: $columns * $col-width
```

## GOOD: math.div (modern Sass)

```sass
@use "sass:math"

.half
  width: math.div($width, 2)
```

## GOOD: Spaced comparison

```sass
@if $size > 10
  font-size: 14px
```

## GOOD: Negative numbers (unary minus is fine)

```sass
.offset
  margin-left: -$spacing
```

## GOOD: Minus in property value (not an operator)

```sass
.animation
  transition: all 0.3s ease-in-out
```

## GOOD: Minus in variable name (not an operator)

```sass
$font-size-sm: 12px
```
