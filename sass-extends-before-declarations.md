<!-- markdownlint-disable MD024 -->

# sass/extends-before-declarations

`@extend` statements must appear before property declarations within a rule
block. This enforces a predictable ordering: extends first, then properties,
making it clear what base styles are inherited vs. overridden.

**Default**: `true`
**Fixable**: No

---

## BAD: @extend after declaration

```sass
.alert
  color: red
  @extend %message-base
```

## BAD: @extend between declarations

```sass
.card
  display: flex
  @extend %rounded
  padding: 16px
```

## BAD: Multiple @extends, some after declarations

```sass
.btn-primary
  @extend %btn-base
  background: blue
  @extend %text-white
```

## GOOD: @extend before all declarations

```sass
.alert
  @extend %message-base
  color: red
```

## GOOD: Multiple @extends before declarations

```sass
.btn-primary
  @extend %btn-base
  @extend %text-white
  background: blue
  padding: 8px 16px
```

## GOOD: @extend before declarations and nesting

```sass
.card
  @extend %rounded
  padding: 16px
  background: white

  .title
    font-weight: bold
```

## GOOD: Rule with only @extend (no declarations)

```sass
.sr-only
  @extend %visually-hidden
```
