<!-- markdownlint-disable MD024 -->

# sass/at-mixin-pattern

Enforce a naming pattern for mixin names in `@mixin` declarations. Default enforces `kebab-case`.

**Default**: `"/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/"`
**Fixable**: No
**Options**: A regex string pattern

---

## BAD: camelCase

```sass
=flexCenter
  display: flex
  align-items: center
  justify-content: center
```

## BAD: snake_case

```sass
=flex_center
  display: flex
```

## BAD: PascalCase

```sass
=FlexCenter
  display: flex
```

## BAD: camelCase with @mixin syntax

```sass
@mixin respondTo($bp)
  @media (min-width: $bp)
    @content
```

## GOOD: kebab-case with = shorthand

```sass
=flex-center
  display: flex
  align-items: center
  justify-content: center
```

## GOOD: kebab-case with @mixin syntax

```sass
@mixin respond-to($bp)
  @media (min-width: $bp)
    @content
```

## GOOD: Single word

```sass
=clearfix
  &::after
    content: ""
    display: table
    clear: both
```

## GOOD: With numbers

```sass
=heading-2
  font-size: 24px
  font-weight: bold
```
