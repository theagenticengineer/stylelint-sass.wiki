<!-- markdownlint-disable MD024 -->

# sass/percent-placeholder-pattern

Enforce a naming pattern for `%placeholder` selectors. Default enforces `kebab-case`.

**Default**: `"/^[a-z][a-z0-9]*(-[a-z0-9]+)*$/"`
**Fixable**: No
**Options**: A regex string pattern

---

## BAD: camelCase

```sass
%visuallyHidden
  position: absolute
```

## BAD: snake_case

```sass
%visually_hidden
  position: absolute
```

## BAD: PascalCase

```sass
%VisuallyHidden
  position: absolute
```

## BAD: Starting with uppercase

```sass
%Hidden
  display: none
```

## GOOD: kebab-case

```sass
%visually-hidden
  position: absolute
  width: 1px
  height: 1px
```

## GOOD: Single word

```sass
%clearfix
  &::after
    content: ""
    display: table
    clear: both
```

## GOOD: Multiple words

```sass
%reset-list
  margin: 0
  padding: 0
  list-style: none
```
