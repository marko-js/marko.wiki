This warning will only be displayed for tags that have opted into using the experimental tag parameters using parenthesis. This feature is now fully enabled however the syntax has changed to use `|pipes|` to avoid conflicting with other language features.

**Old:**
```marko
<match-media({ portrait, landscape })
  portrait="(orientation: portrait)"
  landscape="(orientation: landscape)"
>

  <!-- Render based on portrait or landscape -->

</match-media>
```

**New:**
```marko
<match-media|{ portrait, landscape }|
  portrait="(orientation: portrait)"
  landscape="(orientation: landscape)"
>

  <!-- Render based on portrait or landscape -->

</match-media>
```
