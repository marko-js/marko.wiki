You will see this error if you have a template that is both a [stateful](https://markojs.com/docs/state/) class component _and_ contains `<html>`, `<head>`, or `<body>` elements. Marko does not currently support full-page diffing.

```marko
class {
  onCreate() { this.state = { count: 0 } }
  increment() { this.state.count++ }
}

<!doctype>
<html lang="en">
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
<html lang="en">
<body>
  <h1>Hello, counter</h1>
  <counter/>
</body>
</html>
```

```marko
// components/counter.marko
class {
  onCreate() { this.state = { count: 0 } }
  increment() { this.state.count++ }
}

<output>${state.count}</output>
<button on-click('increment')>++</button>
```

You will also see this error if a class component renders another component, and the rendered component has `<html>`, `<head>`, or `<body>` tags. This usually happens with layout components, like so:

```marko
// page.marko
class {
  onCreate() { this.state = { count: 0 } }
  increment() { this.state.count++ }
}

<my-layout>
  <h1>Hello, counter</h1>
  <output>${state.count}</output>
  <button on-click('increment')>++</button>
</my-layout>
```

```marko
// components/my-layout.marko
<!doctype>
<html lang="en">
<body>
  <${input.renderBody}/>
</body>
</html>
```