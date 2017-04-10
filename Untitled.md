## asciinema tools to record terminal session

## undefined and null

## <meta http-equivalent=""

## Hoisting in javascript
* Any var declaration moved to the very top of the function.
* var has functional scope 
* es6 introduces const and let keyword which has block scope.


## 'use strict'
* Javascript code should be executed in strict mode
* New in javascript1.8.5 (ES5)
* Ignored by earlier version of javascript
* you can not use undeclared variables
```
"use strict";
x = 10;
```

```
"use strict";
myFunction();

function myFunction() {
    y = 3.14;   // This will also cause an error because y is not declared
}
```

```
x = 3.14;       // This will not cause an error. 
myFunction();

function myFunction() {
   "use strict";
    y = 3.14;   // This will cause an error
}
```

* makes it easier to write "secure" JavaScript.
* in normal JavaScript, mistyping a variable name creates a new global variable. In strict mode, this will throw an error, making it impossible to accidentally create a global variable
* 