The easiest way to register a module as a singleton in Hilary is to set the ``singleton`` property to true in the module definition:

```JavaScript
// mySingleton.js
scope.register({
    name: 'mySingleton',
    singleton: true,
    factory: function () {
        return {
            state: 'on'
        };
    }
});
```

Singletons can also be registered by passing an object literal into the factory argument:

```JavaScript
// mySingleton.js
scope.register({
    name: 'mySingleton',
    factory: {
        state: 'on'
    }
});
```

Modules that are registered with factories that accept arguments, but have an empty array assigned to dependencies are also treated as singletons:

```JavaScript
scope.register({
    name: 'sut',
    dependencies: [],
    factory: function (arg1) {
        return {
            state: arg1
        };
    }
});
```

Maybe you're writing a node express app, and you want a single instance of express to be used by your modules:

```JavaScript
scope.register('app', express());
```
