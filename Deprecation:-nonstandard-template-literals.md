Marko’s nonstandard template literals are deprecated in favor of [standard JavaScript template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals).

Migrating to the new syntax should be as straightforward as replacing quotes:

```marko
<div class="${input.classA} ${input.classB}"/>
```

…with backticks:

```marko
<div class=`${input.classA} ${input.classB}`/>
```

There was also a slight quirk with nonstandard template literals that held a single expression. This was treated as passing the value through as-is:

```marko
<my-component number="${1}" variable="${foo}"/>
```

To match this old behavior, pass the value without any surrounding quotes:

```marko
<my-component number=1 variable=foo />
```