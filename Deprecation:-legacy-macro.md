Macro's syntax has changed to better align with the rest of the language. Specifically it now used the new `tag params`.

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