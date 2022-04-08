## Requirements
Before installing **Web Storage for JS**, you need to make sure you have [Node.js](https://nodejs.org)
and [npm](https://www.npmjs.com), the Node.js package manager, up and running.

You can verify if you're already good to go with the following commands:

```shell
node --version
# v17.9.0

npm --version
# 8.5.5
```

> If you plan to play with the package sources, you will also need the latest version of [PowerShell](https://docs.microsoft.com/en-us/powershell).

## Installing with npm package manager

### 1. Install it
From a command prompt, run:

```shell
npm install @cedx/webstorage
```

### 2. Import it
Now in your [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) code, you can use:

```js
import {LocalStorage, SessionStorage} from "@cedx/webstorage";
```