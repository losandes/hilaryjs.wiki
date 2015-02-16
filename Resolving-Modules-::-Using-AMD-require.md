Using the AMD extension, you can resolve modules according to the AMD spec:

```JavaScript
require(function (require, exports, module) {
    var myModule = require('myModule'),
        myOtherModule = require('myOtherModule');
    
    console.log(myModule.message);
    console.log(myOtherModule.message);
});
```

Or:

```JavaScript
require(['myHilaryModule'], function (myHilaryModule) {
    myHilaryModule.go();
});
```