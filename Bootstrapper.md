Hilary includes a Bootstrapper to help you compose and startup your app. It has an asynchronous pipeline, so you can perform io if needed.

## The Bootstrapper Pipeline
Hilary's Bootstrapper has a simple (a)synchronous pipeline with the following components, which are listed in the order in which they are executed. The err object and scope are passed through each component, unless you circumvent that behavior by using the next argument (see the [async example](#asynchronous-bootstrapping)).

1. composeLifecycle
2. composeModules
3. onComposed

None of the components are required when Bootstrapping Hilary, and each component works with or without accepting arguments. 

### Synchronous Bootstrapping

The following example takes advantage of all of these features, synchronously:

```JavaScript
Hilary.scope('app').Bootstrapper({
    composeLifecycle: function (err, scope, pipeline) {
        pipeline.register.before.register(function (err, data) {
            console.log('app::before::register', data.moduleInfo);
        });
    },    
    composeModules: function (err, scope) {
        var singleton = 'hello world!';
        scope.register({ 
            name: 'someSingleton',
            factory: function () { 
                return singleton; 
            } 
        });
    },
    onComposed: function (err, scope) {
        console.log(scope.resolve('someSingleton'));
    }
});
```

### Asynchronous Bootstrapping

The next example shows how you might proceed if you need to take advantage of the async features. 

> Note that if you request the next argument, you must execute it for the pipeline to continue. Simply omit it from your function args if you don't want/need to do that.

```JavaScript
Hilary.scope('app').Bootstrapper({
    composeLifecycle: function (err, scope, pipeline, next) {
        $.get('/pipelines', function (asyncData) {
            pipeline.register.before.register(function (err, eventData) {
                console.log('app::before::register', {
                    eventData: eventData,
                    asyncData: asyncData
                });
            });            
            
            next(err, scope);            
        });
    },    
    composeModules: function (err, scope, next) {
        var singleton = 'hello world!';
        
        $.get('/modules', function (asyncData) {
            scope.register({ 
                name: 'someSingleton', 
                factory: function () { 
                    return { 
                        singleton: singleton, 
                        data: asyncData 
                    }; 
                } 
            });
            
            next(err, scope);
        });
    },
    onComposed: function (err, scope) {
        console.log(scope.resolve('someSingleton'));
    }
});
```
