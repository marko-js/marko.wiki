The nested tag syntax changed in Marko 4 to use [the newer `<@tag>` attribute tag syntax](https://markojs.com/docs/syntax/#attribute-tag). Previously, the syntax was `<parent-tag-name:nested-tag-name>`.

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
