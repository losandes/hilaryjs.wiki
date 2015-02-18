Because Hilary modules are registered by name, registering singletons is trivial. As such, Hilary does not have special features to support them: all you have to do is register your singleton and declare the singleton as your dependency.

```JavaScript
// mySingleton.js
scope.register('mySingletonCtor', function () {
    return {
        state: 'on'
    };
});

// app.js
scope.register('mySingleton', scope.resolve('mySingletonCtor'));
```