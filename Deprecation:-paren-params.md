This warning is only displayed for older tags that opted into using the old experimental parentheses tag parameters.

[This feature is now fully enabled](https://markojs.com/docs/syntax/#parameters), but the syntax changed to use `|pipes|` to avoid conflicting with other language features.

Migrating should be as straightforward as replacing the wrapping parentheses:

```marko
<match-media({ portrait, landscape })
  portrait="(orientation: portrait)"
  landscape="(orientation: landscape)"
>
```

…with wrapping pipes:

```marko
<match-media|{ portrait, landscape }|
  portrait="(orientation: portrait)"
  landscape="(orientation: landscape)"
>
```
