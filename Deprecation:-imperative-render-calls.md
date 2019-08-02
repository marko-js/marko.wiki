Directly rendering by passing around the `out` variable within a template is deprecated in favor of [the `<${dynamic}>` syntax for dynamic tagnames](https://markojs.com/docs/syntax/#dynamic-tagname).

Manual rendering can create code that is hard to follow and impossible for Marko to optimize.

Here are some examples of how you can migrate existing code to use dynamic tagnames and [dynamic attributes](https://markojs.com/docs/syntax/#dynamic-attributes):

1. ```marko
   input.renderBody(out)
   …becomes:
   <${input}/>
   ```
2. ```marko
   input.renderThing(out)
   …becomes:
   <${input.renderThing}/>
   ```
3. ```marko
   input.renderBody(out, attrs)
   …becomes:
   <${input} ...attrs/>
   ```
4. ```marko
   renderBody(out)
   …becomes:
   <${renderBody}/>
   ```
5. ```marko
   input.template.render({ a: "b" }, out)
   …becomes:
   <${input.template} a="b"/>
   ```
6. ```marko
   input.template.renderer({ a: "b" }, out)
   …becomes:
   <${input.template} a="b"/>
   ```
7. ```marko
   input.barRenderer({ a: "b" }, out)
   …becomes:
   <${{ render: input.barRenderer }} a="b"/>
   ```