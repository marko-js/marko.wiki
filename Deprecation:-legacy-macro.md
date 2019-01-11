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
<macro({ firstName, lastName }) name="greeting">
  Hello ${firstName} ${lastName}!
</macro>

<greeting firstName="Michael" lastName="Rawlings"/>
```