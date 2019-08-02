You will see this error if you have a template that is both a [stateful](https://markojs.com/docs/state/) class component and contains `<html>`, `<head>`, or `<body>` elements. Marko does not currently support full-page diffing.

```marko
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<!doctype>
<html>
<body>
  <h1>Hello, counter</h1>
  <output>${state.count}</output>
  <button on-click('increment')>++</button>
</body>
</html>
```

To fix this error, extract the dynamic part to a deeper portion of the tree:

```marko
// page.marko
<!doctype>
<html>
<body>
  <h1>Hello, counter</h1>
  <counter/>
</body>
</html>
```

```marko
// components/counter.marko
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<output>${state.count}</output>
<button on-click('increment')>++</button>
```

You will also see this error if a class component renders another component with `<html>`, `<head>`, or `<body>`. This is most common with layout components:

```marko
// page.marko
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<layout>
  <h1>Hello, counter</h1>
  <output>${state.count}</output>
  <button on-click('increment')>++</button>
</layout>
```

```marko
// components/layout.marko
<!doctype>
<html>
<body>
  <${input.renderBody}/>
</body>
</html>
```