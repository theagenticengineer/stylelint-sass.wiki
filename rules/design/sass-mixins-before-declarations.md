<!-- markdownlint-disable MD024 -->

# sass/mixins-before-declarations

`@include` (or `+` shorthand) statements must appear before property
declarations within a rule block. This enforces a predictable ordering so
mixin outputs are clearly separated from local overrides.

**Default**: `true`
**Fixable**: No
**Options**:

- `ignore: ["mixin-name"]` — exempt specific mixins
  (e.g., media query mixins often wrap content)

---

## BAD: +include after declaration

```sass
.card
  padding: 16px
  +rounded
```

## BAD: @include after declaration

```sass
.card
  padding: 16px
  @include rounded
```

## BAD: Mixin between declarations

```sass
.hero
  display: flex
  +respond-to(md)
    flex-direction: row
  color: white
```

## BAD: Multiple mixins, some after declarations

```sass
.btn
  +reset
  background: blue
  +hover-state
```

## GOOD: Mixins before declarations

```sass
.card
  +rounded
  padding: 16px
  background: white
```

## GOOD: Multiple mixins before declarations

```sass
.btn
  +reset
  +hover-state
  background: blue
  padding: 8px
```

## GOOD: @include syntax before declarations

```sass
.card
  @include rounded
  @include shadow(2)
  padding: 16px
```

## GOOD (with `ignore: ["respond-to"]`): Responsive mixin wrapping @content is exempt

```sass
.grid
  +flex-layout
  display: grid
  gap: 16px
  +respond-to(md)
    grid-template-columns: repeat(2, 1fr)
```

## GOOD: Only mixins, no declarations

```sass
.icon
  +size(24px)
  +center
```
