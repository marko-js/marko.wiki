#### `w-id` → `key`

**Old:**

```marko
<div w-id="foo"/>
```

**New:**

```marko
<div key="foo"/>
```

Related Docs: http://markojs.com/docs/components/#codekeycode

#### `w-for` → `for:scoped`

**Old:**

```marko
<label w-for="name">Name</label>
<input type="text" w-id="name"/>
```

**New:**

```marko
<label for:scoped="name">Name</label>
<input type="text" id:scoped="name"/>
```

Related Docs: http://markojs.com/docs/components/#codekeycode_1

#### `widget.elId` → `:scoped`

You can use `:scoped` on any attribute to reference a scoped value.  This value will be unique to this component instance and is useful for other attributes that take an `id` to reference, so you can use a scoped `id` instead.

**Old:**

```marko
<button aria-describedby=widget.elId("tooltip")>...</button>
<div w-id="tooltip" role="tooltip">...</div>
```

**New:**

```marko
<button aria-describedby:scoped="tooltip">...</button>
<div id:scoped="tooltip" role="tooltip">...</div>
```

Related Docs: http://markojs.com/docs/components/#codekeycode_1

#### `w-preserve` → `no-update`

**Old:**

```marko
<div w-preserve>
   ...
</div>
```

**New:**

```marko
<div no-update>
   ...
</div>
```

#### `w-preserve-attrs` → `:no-update`

**Old:**

```marko
<div class="foo" w-preserve-attrs="class">
   ...
</div>
```

**New:**

```marko
<div class:no-update="foo">
   ...
</div>
```

#### `w-on-*` → `on-*()`

**Old:**

```marko
<button w-on-click="handleClick">click me</button>
```

or

```marko
<button w-onClick="handleClick">click me</button>
```

**New:**

```marko
<button on-click('handleClick')>click me</button>
```

The new syntax support binding additional arguments.

Related Docs: http://markojs.com/docs/components/#event-handling