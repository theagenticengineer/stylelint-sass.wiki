<!-- markdownlint-disable MD024 -->

# sass/no-duplicate-dollar-variables

Disallow duplicate `$variable` declarations within the same scope.
Duplicate declarations silently override, making values unpredictable.

**Default**: `true`
**Fixable**: No
**Options**:

- `ignoreInside: ["at-rule", "if-else"]` — ignore duplicates inside
  certain constructs
- `ignoreDefaults: true` — ignore variables using `!default`

---

## BAD: Duplicate at root scope

```sass
$color: red
$color: blue
```

## BAD: Duplicate inside same rule block

```sass
.component
  $size: 16px
  $size: 20px
  font-size: $size
```

## BAD: Duplicate across declarations in same scope

```sass
$spacing: 8px
$primary: blue
$spacing: 12px
```

## GOOD: Unique variable names

```sass
$spacing-sm: 4px
$spacing-md: 8px
$spacing-lg: 16px
```

## GOOD: Same name in different scopes

```sass
$color: red

.component
  $color: blue
  color: $color
```

## GOOD (with `ignoreDefaults: true`): !default re-declaration is a pattern used for configuration

```sass
$primary: blue !default
$primary: red
```

## GOOD (with `ignoreInside: ["if-else"]`): Conditional assignment

```sass
$theme: light

@if $theme == dark
  $bg: #111
@else
  $bg: #fff
```

## GOOD: Different variables

```sass
$font-family: sans-serif
$font-size: 16px
$font-weight: 400
```
