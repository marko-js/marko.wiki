[The `<for>` tag](https://markojs.com/docs/core-tags/#for) has [been updated](https://github.com/marko-js/marko/pull/1238) to take advantage of [tag parameters](https://markojs.com/docs/syntax#parameters).

Previously, `<for>` lived in an [uncanny valley](https://github.com/marko-js/marko/issues/577) of being _almost_ JavaScript, but with a bunch of extras. The new version uses tag parameters to support its three common variants without custom syntax. ([See the changing pull request](https://github.com/marko-js/marko/pull/1238) for more examples of the old `<for>` syntax.)

## Lists

```marko
<for(item in array)>
```
…becomes:

```marko
<for|item| of=array>
```

## Properties

```marko
<for(key, val in object)>
```

…becomes:

```marko
<for|key, value| in=object>
```

## Ranges

```marko
<for(i from 0 to 10 step 2)>
```

…becomes:

```marko
<for|i| from=0 to=10 step=2>
```