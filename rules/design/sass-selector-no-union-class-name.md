<!-- markdownlint-disable MD024 -->

# sass/selector-no-union-class-name

Disallow using the parent selector (`&`) to construct union class names
like `&-suffix` or `&_suffix`. These create class names that cannot be
searched in the codebase because the final name (e.g. `.block-element`)
never appears literally in the source.

**Default**: `true`
**Fixable**: No

---

## BAD: Union with hyphen — .nav-item can't be found via search

```sass
.nav
  &-item
    display: inline-block
```

## BAD: Union with underscore — .card_header is unsearchable

```sass
.card
  &_header
    font-weight: bold
```

## BAD: CamelCase concatenation — .btnPrimary is unsearchable

```sass
.btn
  &Primary
    background: blue
```

## BAD: BEM modifier — .btn--disabled is unsearchable

```sass
.btn
  &--disabled
    opacity: 0.5
    pointer-events: none
```

## BAD: Deep nesting compounds the problem — Produces .nav-list-item

```sass
.nav
  &-list
    margin: 0
    &-item
      display: inline
```

## GOOD: Descendant selector — & is followed by a space

```sass
.nav
  & .item
    display: inline-block
```

## GOOD: Compound selector — appends a class, not a string

```sass
.btn
  &.is-active
    background: green
```

## GOOD: Pseudo-class — not concatenation

```sass
.link
  &:hover
    text-decoration: underline
```

## GOOD: Pseudo-element — not concatenation

```sass
.icon
  &::before
    content: ""
    display: block
```

## GOOD: Standalone class — the name is searchable as-is

```sass
.nav-item
  display: inline-block
```

## GOOD: Adjacent sibling combinator — not concatenation

```sass
.card
  & + .card
    margin-top: 16px
```
