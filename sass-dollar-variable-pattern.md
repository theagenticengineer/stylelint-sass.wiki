<!-- markdownlint-disable MD024 -->

# sass/dollar-variable-pattern

Enforce a naming pattern for `$variable` declarations. Default enforces `kebab-case`.

**Default**: `"/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/"`
**Fixable**: No
**Options**: A regex string pattern

---

## BAD: camelCase

```sass
$fontSize: 16px
```

## BAD: snake_case

```sass
$font_size: 16px
```

## BAD: PascalCase

```sass
$FontSize: 16px
```

## BAD: SCREAMING_CASE

```sass
$FONT_SIZE: 16px
```

## BAD: Starting with number

```sass
$1st-color: red
```

## BAD: Double hyphens

```sass
$font--size: 16px
```

## BAD: Inside a rule

```sass
.component
  $myColor: blue
  color: $myColor
```

## GOOD: kebab-case

```sass
$font-size: 16px
$primary-color: #036
$border-radius-sm: 4px
```

## GOOD: Single word

```sass
$spacing: 8px
```

## GOOD: Variable with number

```sass
$heading-2: 24px
$z-index-100: 100
```

## GOOD: Inside a rule

```sass
.component
  $local-color: blue
  color: $local-color
```

---

## Custom configuration example

Allow SCREAMING_SNAKE_CASE for constants:

```json
{
  "sass/dollar-variable-pattern": "/^[a-z][a-z0-9]*(-[a-z0-9]+)*$|^[A-Z][A-Z0-9]*(_[A-Z0-9]+)*$/"
}
```
