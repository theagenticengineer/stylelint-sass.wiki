<!-- markdownlint-disable MD024 -->

# sass/at-function-pattern

Enforce a naming pattern for `@function` names. Default enforces `kebab-case`.

**Default**: `"/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/"`
**Fixable**: No
**Options**: A regex string pattern

---

## BAD: camelCase

```sass
@function toRem($px)
  @return math.div($px, 16) * 1rem
```

## BAD: snake_case

```sass
@function to_rem($px)
  @return math.div($px, 16) * 1rem
```

## BAD: PascalCase

```sass
@function ToRem($px)
  @return math.div($px, 16) * 1rem
```

## BAD: Starting with underscore

```sass
@function _private-helper($val)
  @return $val * 2
```

## GOOD: kebab-case

```sass
@function to-rem($px)
  @return math.div($px, 16) * 1rem
```

## GOOD: Single word

```sass
@function spacing($multiplier)
  @return $multiplier * 8px
```

## GOOD: With numbers

```sass
@function z-index-above($layer)
  @return map-get($z-layers, $layer) + 1
```
