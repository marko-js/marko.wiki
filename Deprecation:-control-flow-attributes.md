The inline control flow attributes `if`, `while`, and `for` are deprecated in favor of their tag counterparts: [`<if>`](https://markojs.com/docs/core-tags/#if-else-if-else), [`<while>`](https://markojs.com/docs/core-tags/#while), and [`<for>`](https://markojs.com/docs/core-tags/#for).

Here’s an example of how to migrate (and hopefully illustrates why you should):

```marko
<img class="large-image placeholder" src="https://via.placeholder.com/350x150" aria-describedby="my-fancy-component" if(input.show) />
```

…now becomes:

```marko
<if(input.show)>
  <img class="large-image placeholder" src="https://via.placeholder.com/350x150" aria-describedby="my-fancy-component" />
</if>
```