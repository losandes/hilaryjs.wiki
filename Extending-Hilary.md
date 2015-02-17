Hilary is designed from the ground up to be extensible. To extend Hilary, use the ``extend`` function on Hilary. The first argument is the name of your extension. The second argument is your extension, which can accept a scope argument. 

The scope that is provided is equivalent of ``this`` (Hilary's internal scope). From the scope, you can access Hilary features, such as ``register`` and ``resolve``. Once your extension is registered on Hilary, all newly created Hilary instances will include your extension.

Here is an example extension that simply logs the registration out to the console after registering a new module:

```JavaScript
(function (exports, Hilary) {
    "use strict";
    
    Hilary.extend('helloRegister', function (scope) {
        return function (moduleName, dependencies, factory) {
            scope.register(moduleName, dependencies, factory);
            console.log('registered', moduleName);
        };
    });

}(
    (typeof module !== 'undefined' && module.exports) ? module.exports : window,
    (typeof module !== 'undefined' && module.exports) && require ? require('hilary') : window.Hilary
));
```

Using your extensions is just like using any other Hilary features.

```JavaScript
var app = new Hilary();

app.helloRegister('hello', function () {
    console.log('hello world!');
});
```