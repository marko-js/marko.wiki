The `<for>` tag has [been updated](https://github.com/marko-js/marko/pull/1238) to take advantage of new language features in Marko. Specifically [tag parameters](https://markojs.com/docs/syntax#parameters).

Previously the `<for>` tag lived in an [uncanny valley](https://github.com/marko-js/marko/issues/577) like state of being _almost_ JavaScript, but with a bunch of extras. The new version uses tag parameters and supports the three common variants without any custom syntax. See the [original pr](https://github.com/marko-js/marko/pull/1238) for more examples of the old `<for>` syntax.


## Lists
**Old:**
```marko
<for(item in array)>
```

**New:**
```marko
<for|item| of=array>
```

## Properties
**Old:**
```marko
<for(key, val in object)>
```

**New:**
```marko
<for|key, value| in=object>
```

## Ranges
**Old:**
```marko
<for(i from 0 to 10 step 2)>
```

**New:**
```marko
<for|i| from=0 to=10 step=2>
```

For more details on the modern `<for>` tag, [checkout the new documentation](https://markojs.com/docs/core-tags#for).