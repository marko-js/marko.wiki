Calling a tag with body-only-if attribute has been deprecated in favor of using dynamic tag names.
In order to not render a tag, but to render the body you should pass a null dynamic tag attribute

Here are some examples of how to do it

1. `<span body-only-if(input.skip)>Body</span>` ➔ `<${input.skip ? null : 'span'>Body</>`
2. `<MyComponent body-only-if(input.skip)>ComponentBody</MyComponent>` ➔ 
`import MyComponent from './path/to/component'
<${input.skip ? null : MyComponent}>ComponentBody</>`

We recommend putting a state variable in component and either setting that as null or as the given tag to render in order to make the code neater. 