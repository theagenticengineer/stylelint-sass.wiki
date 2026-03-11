<!-- markdownlint-disable MD024 -->

# sass/no-debug

Disallow `@debug` statements. These are development helpers that should not ship to production.

**Default**: `true`
**Fixable**: No

---

## BAD: @debug with string

```sass
$width: 100px
@debug "width is #{$width}"
```

## BAD: @debug with expression

```sass
$map: (a: 1, b: 2)
@debug map-get($map, a)
```

## BAD: @debug inside mixin

```sass
=responsive($bp)
  @debug "breakpoint: #{$bp}"
  @media (min-width: $bp)
    @content
```

## BAD: @debug inside function

```sass
@function double($n)
  @debug $n * 2
  @return $n * 2
```

## BAD: @debug nested inside rule

```sass
.component
  @debug &
  color: red
```

## GOOD: No @debug anywhere

```sass
$width: 100px

.container
  max-width: $width
```

## GOOD: @warn is allowed (separate rule)

```sass
=deprecated-mixin
  @warn "This mixin is deprecated"
  display: block
```

## GOOD: @error is allowed

```sass
@function require-positive($n)
  @if $n < 0
    @error "Expected positive number, got #{$n}"
  @return $n
```
