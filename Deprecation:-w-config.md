`getWidgetConfig` and the `w-config` attribute have been deprecated as Marko 4 now provides `this.input` in the `onMount` method which has a similar effect.

**Old:**

_index.js_
```js
// ...
init(config) {
   $(this.el).dataTable(config);
}
// ...
```

_template.marko_
```marko
<div w-bind w-config={
  paginate: input.paginate,
  scrollY: input.scrollY
}>
  <!-- ... -->
</div>
```

**New:**

`init` has been renamed to the more appropriate `onMount` which better describes where in a component's lifecycle it is called.  `getWidgetConfig` is no longer necessary (or called) and `w-config` is ignored because we can access `this.input`.

_component.js_
```js
// ...
onMount() {
   $(this.el).dataTable({
      paginate: this.input.paginate,
      scrollY: this.input.scrollY
   });
}
// ...
```