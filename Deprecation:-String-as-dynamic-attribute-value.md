Passing a string as a value for [dynamic attributes](https://markojs.com/docs/syntax/#dynamic-attributes) is deprecated. The examples below use the old `<div ${attrs}/>` syntax, but if you've run migrations these may use the new `...spread` syntax.

## Examples

### To conditionally render an attribute

**Old:**
```marko
<div ${test ? "someAttr" : ""}/>
```

Instead you should use a [boolean attribute](https://markojs.com/docs/syntax/#boolean-attributes).

**New:**
```marko
<div someAttr=test/>
```

### To provide multiple dynamic attributes

**Old:**
```marko
<div ${`x=${foo} y="bar"`}/>
```

Instead you should use [spread attributes](https://markojs.com/docs/syntax/#dynamic-attributes) with an object.

**New:**
```marko
<div ...{ x:foo, y:"bar" }/>
```