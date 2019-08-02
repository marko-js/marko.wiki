#### Widget body

The `w-body` attribute is deprecated in favor of [the `<${dynamicTagname}/>` syntax](https://markojs.com/docs/syntax/#dynamic-tagname).


```js
getInitialBody(input, out) {
   return input.renderBody || input.label
}
```

```marko
<button>
  <span w-body/>
</button>
```

…becomes:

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
