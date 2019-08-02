The `<include>` tag is deprecated in favor of either [`<${dynamic}/>` tagnames](https://markojs.com/docs/syntax/#dynamic-tagname) or [dynamic text `${placeholders}`](https://markojs.com/docs/syntax/#dynamic-text).

## Rendering another template via its path

```marko
<include('../../layouts/site-layout.marko')>
  Hello World
</include>
```

…now uses [the `import` statement](https://markojs.com/docs/syntax/#importing-external-files) and a dynamic tagname:

```marko
import Layout from "../../layouts/site-layout.marko"

<${Layout}>
  Hello World
</>
```

## `data`/`input` to be used inside templates

```marko
<include('../../layouts/site-layout.marko', input)>
  Hello World
</include>
```

```marko
import Layout from "../../layouts/site-layout.marko"

<${Layout} ...input>
  Hello World
</>
```

## Rendering a dynamic `renderBody`

```marko
<include(input.body)/>
```

This is now replaced completely by dynamic tagnames:

```marko
<${input.body}/>
```

## Writing arbitrary strings

```marko
$ const text = "hi"

<p>
  <include(text)/>
</p>
```

This is now replaced entirely by dynamic text placeholders:

```marko
$ const text = "hi"

<p>
  ${text}
</p>
```