The `layout` tags have been deprecated in favor of using `<${dynamic}/>` as shown below:

#### `<layout-use>` → Layout components with `<@tags>` (or `import`)

**Old:**

```marko
<layout-use('../../layouts/site-layout.marko')>
    <layout-put into="body">
        Hello World
    </layout-put>
</layout-use>
```

**New:**

```marko
import SiteLayout from '../../layouts/site-layout.marko';

<${SiteLayout}>
    <@body>
        Hello World
    </@body>
</>
```

**New (Recommended):**

```marko
<site-layout>
    <@body>
        Hello World
    </@body>
</site-layout>
```

Related Docs: http://markojs.com/docs/custom-tags/#writing-custom-tags

#### `<layout-placeholder>` → `<${dynamic}>`

**Old:**

```marko
<!doctype>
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
<!doctype>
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

##### Without fallback content

**Old:**

```marko
<!doctype>
<html>
<body>
    <layout-placeholder name="body"/>
</body>
</html>
```

**New:**

```marko
<!doctype>
<html>
<body>
    <${input.body}/>
</body>
</html>
```

Related Docs: http://markojs.com/docs/core-tags/#layouts-with-nested-attributes
