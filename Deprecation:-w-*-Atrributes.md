`w-on-*` → `on-*()`

Old:

```
<button w-on-click="handleClick">click me</button>
```
or
```
<button w-onClick="handleClick">click me</button>
```
New:
```
<button on-click('handleClick')>click me</button>
```
The new syntax support binding additional arguments.

Related Docs: http://markojs.com/docs/components/#event-handling