<!-- markdownlint-disable MD024 -->

# sass/declarations-before-nesting

Property declarations must appear before nested rules within a rule block.
This enforces a predictable ordering: extends, then mixins, then
declarations, then nested rules.

**Default**: `true`
**Fixable**: No

---

## BAD: Nested rule before declaration

```sass
.card
  .title
    font-weight: bold
  padding: 16px
```

## BAD: Mixed ordering

```sass
.nav
  color: white
  .item
    display: inline-block
  background: navy
```

## BAD: Pseudo-selector nesting before declaration

```sass
.link
  &:hover
    text-decoration: underline
  color: blue
```

## BAD: Parent selector nesting before declaration

```sass
.btn
  &--primary
    background: blue
  padding: 8px 16px
```

## GOOD: Declarations before nested rules

```sass
.card
  padding: 16px
  background: white

  .title
    font-weight: bold

  .body
    line-height: 1.5
```

## GOOD: Full ordering: extends → mixins → declarations → nested

```sass
.card
  @extend %rounded
  +shadow(2)
  padding: 16px
  background: white

  .title
    font-weight: bold
```

## GOOD: Pseudo-selectors after declarations

```sass
.link
  color: blue
  text-decoration: none

  &:hover
    text-decoration: underline

  &:focus
    outline: 2px solid blue
```

## GOOD: BEM modifier after declarations

```sass
.btn
  padding: 8px 16px
  border: none

  &--primary
    background: blue

  &--secondary
    background: gray
```
