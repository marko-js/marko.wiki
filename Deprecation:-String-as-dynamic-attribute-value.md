Passing a string as a value for [dynamic attributes](https://markojs.com/docs/syntax/#dynamic-attributes) is deprecated. The examples below use the old `<div ${attrs}/>` syntax, but if you’ve run migrations these may use the new `...spread` syntax.

## Conditionally rendering an attribute

```marko
<input ${input.isRequired ? "required" : ""}/>
```

Instead, use [boolean attributes](https://markojs.com/docs/syntax/#boolean-attributes):

```marko
<input required=input.isRequired />
```

**ℹ️ Note:** For attributes such as [`aria-expanded`](https://www.w3.org/TR/wai-aria-1.1/#aria-expanded) and [`contenteditable`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/contenteditable) that are specced to have meaning when their value is `"false"`, use the literal string `"false"`:

```marko
<p aria-expanded="false" contenteditable='false'/>
``` 

## Providing multiple dynamic attributes

```marko
<img ${`src=${markoLogoUrl} alt="Marko"`}/>
```

Instead, use [dynamic spread attributes](https://markojs.com/docs/syntax/#dynamic-attributes) with an object.

```marko
<img ...{ src: markoLogoUrl, alt: "Marko" }/>
```