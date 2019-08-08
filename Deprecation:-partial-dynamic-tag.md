Using a partial dynamic tag (`<partial-${dynamic}>`) has been deprecated to prefer the regular dynamic tag with string concatenation. There where limited use cases for this alternative shorthand, and it was previously not documented.

Here’s what it looks like to move from the partial dynamic tag syntax, to a regular dynamic tag:

```marko
<h${input.size} class="my-class" foo="bar">
    My nested content
</>

```

The preferred syntax to achieve this:

```marko
<${"h" + input.size} class="my-class" foo="bar">
    My nested content
</>
```