The `<include>` tag has been deprecated in favor of using either the `<${dynamic}/>` tag or a `${placeholder}`.

Here are some examples of how you can migrate your existing code:


### When using include to render another template via providing a string path.

**Old:**
```marko
<include('../../layouts/site-layout.marko')>
    Hello World
</include>
```

**New:**
```marko
import Layout from "../../layouts/site-layout.marko"

<${Layout}>
  Hello World
</>
```

### When using `data` to send in an object to be used inside template as (e.g. `data.foo`)

```marko
<include('../../layouts/site-layout.marko', data)>
    Hello World
</include>
```

**New:**
```marko
import Layout from "../../layouts/site-layout.marko"

<${Layout} ...data>
  Hello World
</>
```


### When using include to render a dynamic renderBody.

**Old:**
```marko
<include(input.body)/>
```

**New:**
```marko
<${input.body}/>
```

### When using include to write an arbitrary string.

**Old:**
```marko
$ const text = "hi"

<div>
  <include(text)/>
</div>
```

**New:**
```marko
$ const text = "hi"

<div>
  ${text}
</div>
```