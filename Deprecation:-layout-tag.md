The `<layout-*>` tags are deprecated, replaced with first-class language support for [custom tags](http://markojs.com/docs/custom-tags/) and [attribute tags](https://markojs.com/docs/syntax/#attribute-tag).

## `<layout-use>` → Layout components with `<@tags>` (or `import`)

**Old:**

```marko
<layout-use('../../layouts/site-layout.marko')>
  <layout-put into="body">
    Hello World
  </layout-put>
</layout-use>
```

**New (Recommended):**

```marko
<site-layout>
  <@body>
    Hello World
  </@body>
</site-layout>
```

However, you can also manually `import` a component, instead of using [tag autodiscovery](https://markojs.com/docs/custom-tags/#how-tags-are-discovered):

```marko
import SiteLayout from '../../layouts/site-layout.marko';

<${SiteLayout}>
  <@body>
    Hello World
  </@body>
</>
```

## `<layout-placeholder>` → `<${dynamic}>`

**Old:**

```marko
<!doctype html>
<html>
<body>
  <layout-placeholder name="body">
    Default body content
  </layout-placeholder>
</body>
</html>
```

**New:**

```marko
<!doctype html>
<html>
<body>
  <if(input.body)>
    <${input.body}/>
  </if>
  <else>
    Default body content
  </else>
</body>
</html>
```

### Without fallback content

**Old:**

```marko
<!doctype html>
<html>
<body>
  <layout-placeholder name="body"/>
</body>
</html>
```

**New:**

```marko
<!doctype html>
<html>
<body>
  <${input.body}/>
</body>
</html>
```
