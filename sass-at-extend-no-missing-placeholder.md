<!-- markdownlint-disable MD024 -->

# sass/at-extend-no-missing-placeholder

`@extend` should only be used with `%placeholder` selectors, not classes or
other selectors. Extending non-placeholder selectors leads to unexpected
selector bloat in compiled CSS.

**Default**: `true`
**Fixable**: No

---

## BAD: Extending a class

```sass
.error
  color: red

.alert
  @extend .error
```

## BAD: Extending an element

```sass
.nav-item
  @extend a
```

## BAD: Extending an ID

```sass
.widget
  @extend #main
```

## BAD: Extending a compound selector

```sass
.btn-primary
  @extend .btn.large
```

## BAD: Extending a class inside a nested rule

```sass
.card
  .header
    @extend .title
```

## GOOD: Extending a placeholder

```sass
%visually-hidden
  position: absolute
  width: 1px
  height: 1px
  clip: rect(0 0 0 0)
  overflow: hidden

.sr-only
  @extend %visually-hidden
```

## GOOD: Multiple placeholder extends

```sass
%reset-list
  margin: 0
  padding: 0
  list-style: none

%inline-items
  display: flex

.nav
  @extend %reset-list
  @extend %inline-items
```

## GOOD: Placeholder extend inside nested rule

```sass
%text-truncate
  overflow: hidden
  text-overflow: ellipsis
  white-space: nowrap

.card
  .title
    @extend %text-truncate
```
