<!-- --- title: foop -->

The `<async-fragment>` tag and its friends are deprecated in favor of [the `<await>` tag](https://markojs.com/docs/core-tags/#await).

The effect of the new tags is the same as their deprecated equivalents.

## Asynchronous data providers

```marko
<async-fragment data-provider=input.someData var="someVar" />
```

Instead, use the `<@then>` [attribute tag](https://markojs.com/docs/syntax/#attribute-tag) with a [parameter](https://markojs.com/docs/syntax/#parameters) to rename the variable:

```marko
<await(input.someData)>
  <@then|someVar|></@then>
</await>
```

## Asynchronous delivery of server-rendered templates

```marko
<async-fragments />
```

…becomes the `client-reorder` attribute on `<await>`:

```marko
<await client-reorder />
```

## Placeholders

```marko
<async-fragment-placeholder>Loading…</async-fragment-placeholder>
```

…becomes the `<@placeholder>` [attribute tag](https://markojs.com/docs/syntax/#attribute-tag) as a child of `<await>`:

```marko
<await>
  <@placeholder>Loading…</@placeholder>
</await>
```

## Errors

```marko
<async-fragment-error>Request errored</async-fragment-error>
```

Promise rejections now display content with `<@catch>` attribute tags:

```marko
<await>
  <@catch>Request errored</@catch>
</await>
```

## Timeouts

```marko
<async-fragment-timeout>Request timed out</async-fragment-timeout>
```

Timeout messages are now a special case of catching promise rejections, using `<@catch>` and a `timeout` attribute:

```marko
<await timeout=5000>
  <@catch|err|>
    <if(err.name === "TimeoutError")>Request timed out</if>
  </@catch>
</await>
```



