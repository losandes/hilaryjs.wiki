You can dispose modules, or even the entire container.

```JavaScript
// dispose a single module
scope.dispose('myModule');

// dispose multiple modules
scope.dispose(['myModule', 'myOtherModule']);

// dispose all modules on the container
scope.dispose();
```