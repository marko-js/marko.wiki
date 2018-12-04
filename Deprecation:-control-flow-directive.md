The inline control flow attributes (`<div if(x)>`, `<div while(true)>`, `<div for(;true;)>`) have been deprecated in favor of using their tag counterparts.

Here is an example of how you can migrate this (and hopefully illustrates why we are doing this)

```marko
<img class="large-image placeholder" src="https://via.placeholder.com/350x150" aria-describedby="my-fancy-component" if(input.show)/>
```

Should become

```marko
<if(input.show)>
  <img class="large-image placeholder" src="https://via.placeholder.com/350x150" aria-describedby="my-fancy-component"/>
</if>
```