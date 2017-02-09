The following component class definition will result in an error in a single-file UI component because `extends` is not allowed:

```jsx
class MyComponent extends MyBaseComponent {
}

<div>...</div>
```

UI component classes should not need a class hierarchy.