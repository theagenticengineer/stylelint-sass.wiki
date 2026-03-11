<!-- markdownlint-disable MD024 -->

# sass/selector-no-redundant-nesting-selector

Disallow redundant nesting selectors (`&`) that don't add meaning.
A lone `&` at the start of a selector that doesn't concatenate or use
pseudo-classes/elements produces the same output as omitting it.

**Default**: `true`
**Fixable**: Yes (remove the `&`<!-- markdownlint-disable-line MD038 --> )

---

## BAD: Redundant & with descendant

```sass
.parent
  & .child
    color: red
```

## BAD: Redundant & with child combinator (space after &)

```sass
.parent
  & > .child
    color: red
```

## BAD: Redundant & before element selector

```sass
.nav
  & li
    display: inline
```

## GOOD: No & needed — simple nesting

```sass
.parent
  .child
    color: red
```

## GOOD: & for concatenation (BEM)

```sass
.btn
  &--primary
    background: blue

  &__icon
    margin-right: 8px
```

## GOOD: & for pseudo-class

```sass
.link
  &:hover
    text-decoration: underline

  &:focus-visible
    outline: 2px solid blue
```

## GOOD: & for pseudo-element

```sass
.icon
  &::before
    content: ""
    display: block
```

## GOOD: & in compound selector

```sass
.card
  &.is-active
    border-color: blue
```

## GOOD: & after another selector (parent reference in non-first position)

```sass
.child
  .parent &
    color: red
```

## GOOD: & at root of @at-root

```sass
.component
  @at-root #{&}-wrapper
    display: block
```
