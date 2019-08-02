[The `<await>` tag](https://markojs.com/docs/core-tags/#await) has [been updated](https://github.com/marko-js/marko/pull/1244) to take advantage of new Marko language features: [tag parameters](https://markojs.com/docs/syntax#parameters) and [attribute tags](https://markojs.com/docs/syntax#attribute-tag).

This change removes some redundant attributes, simplifies things, and provides access to the `error` object that the promise rejects with inside `<@catch>`.

The older syntax:

```marko
<await(person from personPromise)>
  <await-placeholder>Loading…</await-placeholder>

  Hello ${person.name}!
</await>
```

…is replaced with `<@placeholder>` and `<@then>` attribute tags:

```marko
<await(personPromise)>
  <@placeholder>Loading…</@placeholder>

  <@then|person|>Hello ${person.name}!</@then>
</await>
```