`<script template-helpers>` and `<script marko-init>` are deprecated in favor of [`static`](https://markojs.com/docs/syntax/#static-javascript) and [`class`](https://markojs.com/docs/class-components/#single-file-components) blocks.

The old `template-helpers` attribute:

```html
<script template-helpers>
   function sum(a, b) {
      return a + b;
   }
</script>

<output>The sum of 1 + 2 is ${sum(1, 2)}</output>
```

…is replaced with the `static` marker:

```jsx
static function sum(a, b) {
   return a + b;
}

<output>The sum of 1 + 2 is ${sum(1, 2)}</output>
```

For more information on the change, see [issue #547](https://github.com/marko-js/marko/issues/547).