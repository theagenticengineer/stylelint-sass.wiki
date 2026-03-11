# sass/at-if-no-null

Disallow explicit `null` comparisons in `@if` conditions, since Sass
truthiness checks already handle `null` implicitly.

**Default**: `true`
**Fixable**: No

---

## BAD: unnecessary != null check

```sass
@if $x != null
  color: red
```

## BAD: comparing to null instead of truthiness check

```sass
@if $x == null
  @warn "x is not set"
```

## BAD: verbose null guard on a realistic variable

```sass
@if $color != null
  background-color: $color
@else
  background-color: transparent
```

## BAD: verbose null guard on a map variable

```sass
@if $map != null
  $value: map-get($map, key)
  font-size: $value
```

## BAD: reversed operand order is equally unnecessary

```sass
@if null != $x
  display: block
```

## GOOD: truthiness check — already false when $x is null

```sass
@if $x
  color: red
```

## GOOD: falsy check — covers null without explicit comparison

```sass
@if not $x
  @warn "x is not set"
```

## GOOD: explicit false check is a different intent, not flagged

```sass
@if $x == false
  @error "x was explicitly set to false"
```

## GOOD: numeric comparison, not a null check

```sass
@if $x > 0
  margin-top: $x
```

## GOOD: boolean combination using truthiness

```sass
@if $x and $y
  border: 1px solid $x
```

## GOOD: type check — not a null comparison

```sass
@if type-of($x) == "number"
  font-size: $x * 1px
```
