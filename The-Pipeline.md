There are several before and after events that you can tie into, to extend Hilary or to impact all registrations or resolutions.  All of these events can be leveraged by registering a function with the appropriate key name.

You can register multiple handlers per-event. Each time you register an event, an additional handler is registered to be fired upon that event.

**tl;dr**
* [``event::name`` (@params)]
* ``hilary::before::register`` (scope, moduleName, moduleDefinition)
* ``hilary::after::register`` (scope, moduleName, moduleDefinition)
* ``hilary::before::resolve`` (scope, moduleName)
* ``hilary::after::resolve`` (scope, moduleName)
* ``hilary::before::new::child`` (scope, options)
* ``hilary::after::new::child`` (scope, options, child)
* ``hilary::error`` (err)

###The before register event

Before a module is registered, the ``hilary::before::register`` event is fired, if a function is registered. It accepts three arguments:

```
@param scope: the current scope
@param moduleName (string): the name of the module
@param moduleDefinition (object literal, function, or HilaryModule): the module definition
```

```JavaScript
scope.registerEvent('hilary::before::register', function(scope, moduleName, moduleDefinition) {
    $(document).trigger('registering::' + moduleName);
});
```

###The after register event

After a module is registered, the ``hilary::after::register`` event is fired, if a funciton is registered. It accepts the same arguments as the ``hilary::before::register`` event.
```JavaScript
scope.registerEvent('hilary::after::register', function(scope, moduleName, moduleDefinition) {
    $(document).trigger('registered::' + moduleName);
});
```

###The before resolve event

Before a module is resolved, the ``hilary::before::resolve`` event is fired, if a function is registered. This module accepts three arguments:

```
@param scope: the current scope
@param moduleName (string): the qualified name that the module can be located by in the scope
```

```JavaScript
scope.registerEvent('hilary::before::resolve', function(scope, moduleName) {
    $(document).trigger('resolving::' + moduleName);
});
```

###The after resolve event

After the module(s) are resolved, the ``hilary::after::resolve`` event is fired, if a function is registered. It accepts the same arguments as the ``hilary::before::resolve`` event.

```JavaScript
scope.registerEvent('hilary::after::resolve', function(scope, moduleName) {
    $(document).trigger('resolved::' + moduleName);
});
```
###The before new child event

Before a new child scope is created, the ``hilary::before::new::child`` event is fired, if a function is registered. It accepts two arguments:

```
@param scope: the current scope
@param options: any options that were passed into createChildContainer
```

```JavaScript
scope.registerEvent('hilary::before::new::child', function (scope, options) {
    $(document).trigger('creatingChildContainer');
});
```

###The after new child event

After a new child scope is created, the ``hilary::after::new::child`` event is fired, if a function is registered. It accepts three arguments:

```
@param scope: the current scope
@param options: any options that were passed into createChildContainer
@param child: the new child hilary instance
```

```JavaScript
scope.registerEvent('hilary::after::new::child', function (scope, options, child) {
    $(document).trigger('createdChildContainer');
});
```

###The error event

When an error is encountered, the ``hilary::error`` event is fired, if a function is registered. It accepts one argument:

```
@param err: the error that was thrown
```

```JavaScript
scope.registerEvent('hilary::error', function (err) {
    $(document).trigger('error');
});
```

###Limiting an event to one execution

Sometimes we only want an eventHandler to be executed once. All event handlers that are registered in Hilary can be configured to behave this way by adding a ``once`` property to the eventHandler.

```JavaScript
var eventHandler = function(scope, moduleName) {
    if (moduleName === 'someAsyncModule') {
        // do something
    }
};
eventHandler.once = true;

scope.registerEvent('hilary::after::resolve', eventHandler);
```