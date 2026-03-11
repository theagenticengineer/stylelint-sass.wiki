<!-- markdownlint-disable MD024 -->

# sass/no-duplicate-mixins

Disallow duplicate mixin definitions within the same scope. Duplicate
definitions silently override the first, making behavior unpredictable.

**Default**: `true`
**Fixable**: No

---

## BAD: Duplicate mixin at root scope

```sass
=button
  padding: 8px 16px
  border: none

=button
  padding: 12px 24px
  border-radius: 4px
```

## BAD: Duplicate with = shorthand

```sass
=reset
  margin: 0

=reset
  margin: 0
  padding: 0
```

## BAD: Duplicate using @mixin syntax

```sass
@mixin card
  border: 1px solid #ccc

@mixin card
  border: 1px solid #ddd
  border-radius: 8px
```

## BAD: Duplicate with different parameters (still same name)

```sass
=spacing($size)
  padding: $size

=spacing($size, $direction: all)
  padding: $size
```

## GOOD: Unique mixin names

```sass
=button-base
  padding: 8px 16px
  border: none

=button-primary
  +button-base
  background: blue
  color: white
```

## GOOD: Same name in different scopes (file-level vs namespaced via @use)

```sass
// In _buttons.sass:
=reset
  all: unset

// In _forms.sass:
=reset
  margin: 0
```

## GOOD: Single mixin definition

```sass
@mixin respond-to($bp)
  @media (min-width: $bp)
    @content
```
