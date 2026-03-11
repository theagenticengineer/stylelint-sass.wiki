<!-- markdownlint-disable MD024 -->

# sass/no-color-literals

Disallow color literals (hex, named colors, rgb/hsl) used directly in
property declarations. Colors should be stored in variables or accessed
via design tokens for consistency and maintainability.

**Default**: `"warning"`
**Fixable**: No
**Options**:

- `allowInVariables: true` — allow color literals in `$variable`
  assignments (default: true)
- `allowInFunctions: true` — allow color literals as function
  arguments (default: false)
- `allowedColors: ["transparent", "currentColor", "inherit"]` —
  colors exempt from the rule

---

## BAD: Hex in property

```sass
.header
  background: #336699
```

## BAD: Named color in property

```sass
.error
  color: red
```

## BAD: Short hex in property

```sass
.link
  color: #036
```

## BAD: rgb() in property

```sass
.overlay
  background: rgb(0, 0, 0)
```

## BAD: hsl() in property

```sass
.accent
  color: hsl(210, 100%, 50%)
```

## BAD: rgba() in property

```sass
.modal-backdrop
  background: rgba(0, 0, 0, 0.5)
```

## BAD: Color in shorthand

```sass
.card
  border: 1px solid #ccc
```

## GOOD: Variable reference

```sass
$primary: #036

.link
  color: $primary
```

## GOOD: Color in variable declaration (allowInVariables: true)

```sass
$error-color: red
$primary: #336699
$overlay-bg: rgba(0, 0, 0, 0.5)
```

## GOOD: Allowed color keywords

```sass
.hidden
  color: transparent

.icon
  fill: currentColor

.reset
  color: inherit
```

## GOOD: Namespaced color functions with variables

```sass
@use "sass:color"

$primary: #036

.link
  &:hover
    color: color.adjust($primary, $lightness: -10%)
```

## GOOD: Design token map

```sass
$colors: (primary: #036, secondary: #963, error: #c00)

.alert
  color: map-get($colors, error)
```
