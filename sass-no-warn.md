<!-- markdownlint-disable MD024 -->

# sass/no-warn

Disallow `@warn` statements. Warnings clutter build output and may indicate incomplete migrations.

**Default**: `true`
**Fixable**: No

---

## BAD: @warn at root level

```sass
@warn "Deprecated stylesheet loaded"
```

## BAD: @warn inside mixin

```sass
=old-clearfix
  @warn "Use modern clearfix instead"
  overflow: hidden
```

## BAD: @warn inside function

```sass
@function to-rem($px)
  @warn "to-rem() is deprecated, use math.div()"
  @return $px / 16 * 1rem
```

## BAD: @warn inside conditional

```sass
=spacing($size)
  @if $size == "small"
    @warn "Use 'sm' token instead of 'small'"
  padding: $size
```

## GOOD: No @warn anywhere

```sass
=clearfix
  &::after
    content: ""
    display: table
    clear: both
```

## GOOD: @error is allowed (different purpose)

```sass
@function require-unit($val)
  @if unitless($val)
    @error "Expected value with unit, got #{$val}"
  @return $val
```

## GOOD: @debug is allowed (separate rule)

```sass
@debug "loaded theme"
```
