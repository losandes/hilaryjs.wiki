Registered modules require a name and a factory, at a minimum. They may also have dependencies. This first example has no dependencies and will be executed upon being resolved.

```JavaScript
scope.register({
    name: 'myModule',
    factory: function () {
        return 'do something!';
    }
});
```

The next example is much like the first, but the factory accepts an argument without declaring dependencies. Hilary will return the function as-is, since there is no information to help satisfy the arguments. This is useful for creating factories and registering functions directly.

```JavaScript
scope.register({
    name: 'myFactory',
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
    dependencies: ['myModule', 'myFactory', 'myOtherModule'],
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
    dependencies: ['myModule', 'myFactory', 'myOtherModule'],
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