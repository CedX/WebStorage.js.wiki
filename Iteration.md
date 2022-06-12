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

The `Storage` class is iterable: it implements the [`KeyValueIterable<String, String>`](https://api.haxe.org/KeyValueIterable.html) protocol.
You can go through all key/value pairs contained using a `for` loop:

```haxe
import webstorage.Storage;

function main() {
  final localStorage = Storage.local();
  localStorage.set("foo", "bar");
  localStorage.set("bar", "baz");
  localStorage.set("baz", "qux");

  for (key => value in localStorage) {
    trace('$key => $value');
    // Round 1: "foo => bar"
    // Round 2: "bar => baz"
    // Round 3: "baz => qux"
  }
}
```

> The order of keys is user-agent defined, so you should not rely on it.

If you have configured the instance to use a [key prefix](Key-prefix), the iteration will only loop over the values that have that same key prefix:

```haxe
import webstorage.Storage;

function main() {
  final sessionStorage = Storage.session();
  sessionStorage.set("foo", "bar");
  sessionStorage.set("prefix:bar", "baz");

  final prefixedStorage = Storage.session({keyPrefix: "prefix:"});
  prefixedStorage.set("baz", "qux");

  for (key => value in prefixedStorage) {
    trace('$key => $value');
    // Round 1: "bar => baz"
    // Round 2: "baz => qux"
  }
}
```

> The prefix is stripped from the keys returned by the iteration.