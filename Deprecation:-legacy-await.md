The `<await>` tag has [been updated](https://github.com/marko-js/marko/pull/1244) to take advantage of new language features in Marko. Specifically [tag parameters](https://markojs.com/docs/syntax#parameters) and [attribute tags](https://markojs.com/docs/syntax#attribute-tags).

This change also removes some redundant attributes, simplifies things and provides access to the `error` object that the promise rejected with.

**Old:**
```marko
<await(person from personPromise)>
    <await-placeholder>
        Loading...
    </await-placeholder>

    <div>Hello ${person.name}!</div>
</await>
```

**New:**
```marko
<await(personPromise)>
    <@placeholder>
        Loading...
    </@placeholder>

    <@then|person|>
        <div>Hello ${person.name}!</div>
    <@then>
</await>
```