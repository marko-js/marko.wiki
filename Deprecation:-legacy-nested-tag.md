The nested tag syntax has changed in Marko 4 to use the `<@tag>` syntax. Previously the syntax was `<parent-tag-name:nested-tag-name>`.

**Old:**

```marko
<my-tag>
    <my-tag:nested-tag>
      Content
    </my-tag:nested-tag>
</my-tag>
```

**New:**

```marko
<my-tag>
    <@nested-tag>
      Content
    </@nested-tag>
</my-tag>
```
Related Docs: https://markojs.com/docs/core-tags/#layouts-with-nested-attributes
