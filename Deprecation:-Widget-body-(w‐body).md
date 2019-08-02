#### Widget body

The `w-body` attribute is deprecated in favor of using `<${dynamicTag}/>` as shown below.

**Old:**

```js
// ...
getInitialBody(input, out) {
   return input.renderBody || input.label
}
//
```

```marko
<button>
   <div w-body/>
</button>
```

**New:**

```marko
<button>
   <if(input.renderBody)>
      <${input.renderBody}/>
   </if>
   <else>
      ${input.label}
   </else>
</button>
```
