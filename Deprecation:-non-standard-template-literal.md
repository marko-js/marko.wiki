The non standard template literals have been deprecated in favor of using regular JavaScript template literals.

Here are some examples of how you can migrate your existing code:

**Old:**
```marko
<div class="${input.classA} ${input.classB}"/>
```

**New:**
```marko
<div class=`${input.classA} ${input.classB}`/>
```

There was also a slight difference when having a non standard template literal that consisted of only a single expression. Previously this would be treated as passing the value through as is.

**Old:**
```marko
<my-component number="${1}"/>
```

**New:**
```marko
<my-component number=1/>
```