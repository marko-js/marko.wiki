The ID for the root HTML element of a UI component must be static. UI components are uniquely identified by the ID and if the ID changes during a re-render, then diffing/patching will not break.

**Results in an error:**
```marko
$ var id = input.id;

<div id=id/>
```

**Wrapping in a `<div>` will resolve the issue:**
```marko
$ var id = input.id;

<div>
  <div id=id/>
</div>
```