The `var` and `vars` taglib properties are deprecated. Use tag parameters instead.

## Example

To take the example from [`marko-js-samples/scoped-variables`](https://github.com/marko-js-samples/scoped-variables/tree/072da134beb8562459d8a32a1109a6ba7a973257):

In the usage of the tag, remove the `var` attribute and receive the variable as a tag parameter instead:

```diff
- <date-now var="now">
+ <date-now|now|>
    The current time is ${now.time}.
    The current date is ${now.dayOfWeek}, ${now.month} ${now.dayOfMonth}, ${now.year}
  </date-now>
```


And update the `<date-now>` custom tag to remove the `vars` property in the [taglib/date-now/marko-tag.json](https://github.com/marko-js-samples/scoped-variables/blob/072da134beb8562459d8a32a1109a6ba7a973257/taglib/date-now/marko-tag.json) file:
```diff
  {
    "renderer": "./renderer",
-   "@var": "identifier",
-   "vars": [
-     {
-        "name-from-attribute": "var"
-     }
-   ]
  }
```