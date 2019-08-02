Calling a tag with the `body-only-if` attribute is deprecated in favor of [dynamic tagnames](https://markojs.com/docs/syntax/#dynamic-tagname).

In order to not render a tag, but to render [its body content](https://markojs.com/docs/body-content/), pass `null` for its dynamic tagname.

Here’s a a use-case you may have experienced when making web pages: rendering what’s normally a navigation link as plain text if the user is already where the link points to.

```marko
<a body-only-if(input.url === request.url) 
   href=input.url
>
  Body
</a>
```

The new syntax to achieve this:

```marko
<${input.url === request.url ? null : 'a'}
  href=input.url
>
  Body
</>
```