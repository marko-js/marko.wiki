Macro's syntax has changed to better align with the rest of the language. Specifically it now is consistent with the new `tag params` feature for providing values to body content.

**Old:**
```marko
<macro greeting(firstName, lastName)>
  Hello ${firstName} ${lastName}!
</macro>

<greeting firstName="Michael" lastName="Rawlings"/>
<greeting("Michael", "Rawlings"/>
```

**New:**
```marko
<macro|{ firstName, lastName }| name="greeting">
  Hello ${firstName} ${lastName}!
</macro>

<greeting firstName="Michael" lastName="Rawlings"/>
```

### `<macro-body>`

The `<macro-body>` tag is now no longer needed as the parameters provided to a `<macro>` tag are consistent with that of a template. You can render the body content of a modern `<macro>` tag like so:

```marko
<macro|{ renderBody }| name="heading">
  <h1 class="fancy-heading">
    <${renderBody}/>
  </h1>
</macro>

<heading>Hello!</heading>
```