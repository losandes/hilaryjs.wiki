You can install hilary from npm:

```
npm install hilary
```

You can also add it to your package dependencies, and then run ``npm install``:

```JavaScript
"dependencies": {
    "hilary": "2.0.x"
}
```

Once you install Hilary, you can require the constructor and create new scopes. The following example represents several options, of which you would normally pick one:

```JavaScript
var Hilary = require('hilary'),
    async = require('async'),

    scope = new Hilary(),

    amdScope = new Hilary().useAMD(),

    asyncScope = newHilary().useAsync(async),

    multiScope = new Hilary().useAMD().useAsync(async);
```

