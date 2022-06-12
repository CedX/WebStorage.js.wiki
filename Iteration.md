The [`LocalStorage`](Programming-interface) and [`SessionStorage`](Programming-interface) classes are iterable: you can go through all key/value pairs contained using a `for...of` loop.
Each entry is an array with two elements (i.e. the key and the value):

```js
import {LocalStorage} from "@cedx/webstorage";

function main() {
  const storage = new LocalStorage;
  storage.set("foo", "bar");
  storage.set("anotherKey", "anotherValue");

  for (const entry of storage) {
    console.log(entry);
    // Round 1: ["foo", "bar"]
    // Round 2: ["anotherKey", "anotherValue"]
  }
}
```

The `Storage` class is iterable: it implements the [`Symbol.iterator`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) function.
You can go through all key/value pairs contained using a `for...of` loop:

```javascript
import {Storage} from "@cedx/webstorage";

const localStorage = Storage.local()
  .set("foo", "bar")
  .set("bar", "baz")
  .set("baz", "qux");

for (const [key, value] of localStorage) {
  console.log(`${key} => ${value}`);
  // Round 1: "foo => bar"
  // Round 2: "bar => baz"
  // Round 3: "baz => qux"
}
```

> The order of keys is user-agent defined, so you should not rely on it.

If you have configured the instance to use a [key prefix](Key-prefix), the iteration will only loop over the values that have that same key prefix:

```javascript
import {Storage} from "@cedx/webstorage";

const localStorage = Storage.local()
  .set("foo", "bar")
  .set("prefix:bar", "baz");

const prefixedStorage = Storage.local({keyPrefix: "prefix:"})
  .set("baz", "qux");

for (const [key, value] of prefixedStorage) {
  console.log(`${key} => ${value}`);
  // Round 1: "bar => baz"
  // Round 2: "baz => qux"
}
```

> The prefix is stripped from the keys returned by the iteration.