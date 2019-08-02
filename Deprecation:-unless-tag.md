The `<unless>` tag is deprecated in favor of inverting the expression inside [the `<if>` tag](https://markojs.com/docs/core-tags/#if-else-if-else).

```marko
<unless(x)>
 x is falsy!
</unless>
```

…becomes `<if>` with the unary negation operator (`!`):

```marko
<if(!x)>
 x is falsy!
</if>
```