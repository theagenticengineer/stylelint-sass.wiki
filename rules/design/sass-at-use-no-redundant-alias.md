<!-- markdownlint-disable MD024 -->

# sass/at-use-no-redundant-alias

Disallow `@use` rules where the `as` alias matches the default namespace.
Sass already defaults the namespace to the last segment of the URL (without
extension or leading underscore), so an explicit alias that matches adds
noise without changing behavior.

**Default**: `true`
**Fixable**: No

---

## BAD: alias matches filename — redundant

```sass
@use "colors" as colors
```

## BAD: alias matches last path segment — redundant

```sass
@use "src/utils/helpers" as helpers
```

## BAD: alias matches built-in module name — redundant

```sass
@use "sass:math" as math
```

## BAD: another built-in with redundant alias

```sass
@use "sass:color" as color
```

## BAD: alias matches filename without leading underscore — redundant

```sass
@use "_variables" as variables
```

## GOOD: no alias, uses default namespace

```sass
@use "colors"

.link
  color: colors.$primary
```

## GOOD: short alias, different from default namespace

```sass
@use "colors" as c

.link
  color: c.$primary
```

## GOOD: built-in with default namespace

```sass
@use "sass:math"

.half
  width: math.div($width, 2)
```

## GOOD: built-in with short alias

```sass
@use "sass:math" as m

.half
  width: m.div($width, 2)
```

## GOOD: alias differs from default namespace

```sass
@use "variables" as vars

.link
  color: vars.$primary
```

## GOOD: unnamespaced — separate rule (at-use-no-unnamespaced) handles this

```sass
@use "colors" as *
```

## GOOD: @forward is NOT flagged — different semantics

```sass
@forward "colors" as colors
```
