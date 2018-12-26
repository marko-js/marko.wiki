The `<include>` tag has been deprecated in favor of using either the `<${dynamic}/>` tag or a `${placeholder}`.

Here are some examples of how you can migrate your existing code:


### When using include to render another template via providing a string path.

```marko
<include('../../layouts/site-layout.marko')>
    Hello World
</layout-use>
```

Should become:

```marko
import Layout from "../../layouts/site-layout.marko"

<${Layout}>
  Hello World
</>
```

### When using include to render a dynamic renderBody.

```marko
<include(input.body)/>
```

Should become:

```marko
<${input.body}/>
```

### When using include to write an arbitrary string.

```marko
$ const text = "hi"

<div>
  <include(text)/>
</div>
```

Should become:

```marko
$ const text = "hi"

<div>
  ${text}
</div>
```