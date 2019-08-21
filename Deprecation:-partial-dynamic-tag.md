Partial dynamic tags (`<partial-${dynamic}>`) are deprecated to prefer the regular dynamic tag with string concatenation. There were limited use cases for this alternative shorthand, and it was previously undocumented.

Here’s what it looks like to move from the partial dynamic tag syntax:

```marko
<h${input.size}></>
```

…to a regular dynamic tag:

```marko
<${"h" + input.size}></>
```