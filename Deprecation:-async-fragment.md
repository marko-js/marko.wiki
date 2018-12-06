The `<async-fragment>` tag has been deprecated in favor of using the `<await>` tag as shown below:

* `<async-fragment data-provider=data.someData var="someVar" />` ➔ `<await (someVar from data.someData) />`
* `<async-fragments />` ➔ `<await-reorder />`
* `<async-fragment-placeholder>Loading...</async-fragment-placeholder>` ➔ `<await-placeholder>Loading...</await-placeholder>`
* `<async-fragment-timeout>Request timed out</async-fragment-timeout>` ➔ `<await-timeout>Request timed out</await-timeout>`
* `<async-fragment-error>Request errored</async-fragment-error />` ➔ `<await-error>Request errored</await-error>`

The usage of the above tags is same as before.

[Additional Info](https://markojs.com/docs/core-tags/#async-content)