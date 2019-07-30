The `<var>`, `<assign>` and `<invoke>` tags are deprecated in favor of [the `$ inlineJavaScript` syntax](https://markojs.com/docs/syntax/#inline-javascript), as shown below:

## Variable declaration (`<var>`)

```marko
<var name="Frank"/>
```
…becomes:
```marko
$ var name="Frank";
```

Note: [`<var>` is still a standard HTML element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/var), it’s just no longer hijacked for marko’s purposes.

## Variable reassignment (`<assign>`)

```marko
<assign name="Jane"/>
```
…becomes:
```marko
$ name = "Jane";
```

## Expression execution (`<invoke>`)

```marko
<invoke console.log('Hello World')/>
``` 
…becomes:
```marko
$ console.log('Hello World');
```

