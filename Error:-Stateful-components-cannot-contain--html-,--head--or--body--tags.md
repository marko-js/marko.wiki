You will see this error if you have a template that is both a stateful class component and contains `<html>`, `<head>`, or `<body>`.  Marko does not currently support full-page diffing.

_page.marko_
```marko
// could also be in component.js
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<!doctype>
<html>
<body>
  <h1>Hello, counter</h1>
  <div>${state.count}</div>
  <button on-click('increment')>++</button>
</body>
</html>
```

In order to resolve this error, you should extract the dynamic part to a deeper portion of the tree:

_page.marko_
```marko
<!doctype>
<html>
<body>
  <h1>Hello, counter</h1>
  <counter/>
</body>
</html>
```

_components/counter.marko_
```marko
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<div>${state.count}</div>
<button on-click('increment')>++</button>
```

---

You will also see this error if a class component renders another component with `<html>`, `<head>`, or `<body>`.  This is most common with layout components:

_page.marko_
```marko
class {
  onCreate() { this.state = { count:0 } }
  increment() { this.state.count++ }
}

<layout>
  <h1>Hello, counter</h1>
  <div>${state.count}</div>
  <button on-click('increment')>++</button>
</layout>
```

_components/layout.marko_
```marko
<!doctype>
<html>
<body>
  <${input.renderBody}/>
</body>
</html>
```