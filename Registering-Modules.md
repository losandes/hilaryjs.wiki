Registered modules require a name and a factory, at a minimum. They may also have dependencies. This first example has no dependencies and will be executed upon being resolved.

```JavaScript
scope.register({
    name: 'myModule',
    factory: function () {
        return 'do something!';
    }
});
```

The next example is much like the first, but the factory accepts an argument but declares an empty dependency array. Hilary will return the function as-is, since there is no information to help satisfy the arguments. This is useful for creating factories and registering functions directly. Alternatively, you can omit the dependencies property and define a parameterless function that returns the function that accepts the expectation argument.

```JavaScript
scope.register({
    name: 'myFactory',
    dependencies: [],
    factory: function(expectation) {
        return expectation;
    }
});
```

The factory doesn't have to be a function. If you register an object literal, Hilary will wrap the literal in a function, to be executed when resolved:

```JavaScript
scope.register({
    name: 'myOtherModule',
    factory: {
        message: 'say something!'
    }
});
```

This example registers a module that declares its dependencies. When the module is resolved, Hilary will resolve the dependencies, cascade through the dependency graph, and pass the resolved dependencies into the factory as arguments.

```JavaScript
scope.register({
    name: 'myHilaryModule',
    // You don't have to declare the dependencies if the names of your arguments match registered modules
    // dependencies: ['myModule', 'myFactory', 'myOtherModule'],
    factory: function (myModule, myFactory, myOtherModule) {
        return {
            go: function () {
                console.log(myModule);                       // prints 'do something!'
                console.log(myFactory('expect something!')); // prints 'expect something!'
                console.log(myOtherModule.message);          // prints 'say something!'
            }
        };
    }
});
```

Now - to put it all together:

```JavaScript
var scope = new Hilary();

scope.register({
    name: 'myModule',
    factory: function () {
        return 'do something!';
    }
});

scope.register({
    name: 'myFactory',
    dependencies: [],
    factory: function(expectation) {
        return expectation;
    }
});

scope.register({
    name: 'myOtherModule',
    factory: {
        message: 'say something!'
    }
});

scope.register({
    name: 'myHilaryModule',
    factory: function (myModule, myFactory, myOtherModule) {
        return {
            go: function () {
                console.log(myModule);                       // prints 'do something!'
                console.log(myFactory('expect something!')); // prints 'expect something!'
                console.log(myOtherModule.message);          // prints 'say something!'
            }
        };
    }
});

scope.resolve('myHilaryModule').go();
```

### Registering Node modules
When registering node modules, it is a best practice is to register a factory that returns the result of the require function, instead of just registering the modules themselves. This approach reduces memory overhead in Hilary, and allows node to behave as it normally would when using the service-location anti-pattern (i.e. node will to do it's own caching and GC, as normal)

```JavaScript
var logger = require('morgan');

scope.register({
    name: 'logger',
    factory: function () {
        return logger;
    }
});
```

Some developers say not to do it the way I'll demonstrate next, because lazy loading your modules can block the thread and cause other issues, but there are cases where this may be more desirable. For instance, if you are using the composition root pattern, require may be executed on startup, anyway.

```JavaScript
scope.register({
    name: 'logger',
    factory: function () {
        return require('morgan');
    }
});
```
