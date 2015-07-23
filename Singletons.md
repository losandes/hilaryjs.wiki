There are several ways to register singletons. The first example can be used exclusively, if you want to keep it simple. Below we'll illustrate several registration techniques that result in a single instance of your module being resolved per application lifecycle.

The easiest way to register a module as a singleton in Hilary is to set the ``singleton`` property to ``true`` in the module definition. This approach is necessary if you are loading modules out of order, and your module has dependencies. The singleton will be created the first time this module is resolved.

```JavaScript
// mySingleton.js
scope.register({
    name: 'mySingleton',
    singleton: true,                            // this tells hilary to 
    dependencies: ['someDependency'],           // only ever resolve one
    factory: function (someDependency) {        // instance of this module
        return {
            state: someDependency.getState()
        };
    }
});
```

Singletons can also be registered by passing an object literal into the factory argument. This is useful if your module has no dependencies, if you are registering things like constants, or if you want to wrap your registration in an iffe to give properties application lifecycle state. The singleton will be created upon registration.

```JavaScript
// mySingleton.js
scope.register({
    name: 'mySingleton',
    factory: {           // register an object literal
        state: 'on'
    }
});
```

Modules that are registered with factories that accept arguments, but have an empty array assigned to dependencies are also treated as singletons. This is useful if your module has no dependencies, if you are registering things like constructors, or if you want to wrap your registration in an iffe to give properties application lifecycle state. The singleton will be created upon registration.

```JavaScript
scope.register({
    name: 'sut',
    dependencies: [],            // set the dependencies to an empty array
    factory: function (arg1) {   // and accept an argument in the factory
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
