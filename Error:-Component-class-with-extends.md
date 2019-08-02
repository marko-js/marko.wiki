The following component class definition in [a single-file component](https://markojs.com/docs/class-components/#single-file-components) will cause an error:

```jsx
class MyComponent extends MyBaseComponent {
  …
}

<section>…</section>
```

`extends` is not allowed inside component classes. Marko component classes should not need a class hierarchy.