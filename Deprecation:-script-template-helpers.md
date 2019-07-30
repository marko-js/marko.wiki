### Deprecate `<script template-helpers>` and `<script marko-init>`

Old:

```html
<script template-helpers>
   function sum(a, b) {
      return a + b;
   }
</script>

<div>The sum of 1 + 2 is ${sum(1, 2)}</div>
```

New:
```jsx
static function sum(a, b) {
   return a + b;
}

<div>The sum of 1 + 2 is ${sum(1, 2)}</div>
```

For more information, check out [issue #547](https://github.com/marko-js/marko/issues/547).