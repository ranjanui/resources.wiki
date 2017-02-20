# ES6
* Standard for scripting language
* Not all features supported by all browser

## Intro
* Superset of ES5 / JAVASCRIPT
* Transpiler - Traceur, **Babel**, (Google Chrome Canary)
* Setup Traceur
- npm install traceur -g
- traceur file1.js //output of file1.js
- traceur --out output.js a.js b.js //compile a.js, b.js to outpul.js 
- traceur --dir inputDir outputDir 
- include output.js to html directly not works
-- for this we need to add traceur.js file which is actually compiler and bootstrap.js

- set harmony flag for chrome: chrome://flags - enable harmony flag



## const
```
 const pi = 3.14;
 pi = 3; //error
```
```
 const x = 19;
 const x = 17; //error
```
```
 const obj = {name: "ranjan", age: 27}
 obj.name = "gautam";
```

## let
* lexical scope (local scope)
```
let x = 10;
```

```

```

## Arrow Function
* Short and concise syntax for writing function
```
var getRegValue = function() {
  return 10;
}
console.log(getRegValue());


const getArrowValue = () => {
  return 10;
}
console.log(getArrowValue());
```

* if function has only one statement, and one param

```
  const getArrowValue = m => 10*m
```

* you have multiple param you parenthesis
```
  const getArrowVal = (m, bonus) => 10*m+bonus;
```

* if you have multiple statement in function
```
  const getArrowVal = (m, bonus) => {
     let x = 10*m + bonus;
     return x;
  }
```
## Lexical this
* Local this to the function
```
var employee = {
  id: 1,
  greet: function() {
    console.log(this.id);
  }
}
employee.greet() //working fine
```

```
var employee = {
  id: 1,
  greet: function() {
    setTimeout(function() {
      console.log(this.id)
    }, 1000)
  }
}
employee.greet() //not working 
```

```
var employee = {
  id: 1,
  greet: function() {
    var that = this;
    setTimeout(function() {
      console.log(that.id)
    }, 1000)
  }
}
employee.greet() //working fine
```

```
var employee = {
  id: 1,
  greet: function() {
    setTimeout(() => {
      console.log(this.id)
    }, 1000)
  }
}
employee.greet() //working fine
```





# Syllabus _ref_: [Understanding ECMAScript 6](https://leanpub.com/understandinges6/read)

* Introduction 
* [Block Binding](https://leanpub.com/understandinges6/read#leanpub-auto-block-bindings)
* const & let - block scoping
* Arrow Function
* 

## Introduction
The JavaScript core language features are defined in a standard called ECMA-262.


## Block Binding
Variable declarations using var are treated as if they are at the top of the function (or global scope, if declared outside of a function) regardless of where the actual declaration occurs; this is called hoisting.

Block-level declarations are those that declare variables that are inaccessible outside of a given block scope. Block scopes, also called lexical scopes, are created:
1. Inside of a function
2. Inside of a block (indicated by the { and } characters)

**let** similar to var but with block level scope
If an identifier has already been defined in a scope, then using the identifier in a let declaration inside that scope causes an error to be thrown.
let will not redefine an identifier that already exists in the same scope
=====================================
var count = 10;
let count = 10; //error thrown
=====================================

on the other hand if we can use same identifier in different scope for let
var count = 30;
// Does not throw an error
if (condition) {
    let count = 40;
    // more code
}
====================================

**const** declaration
once declared a value using const, we can't change it ever and we have to initialized at the time of declaration.
eg: const max_size; //throw error
    const max_size = 20; //valid
reassigning value to const will throw an error

Accessing variable defined by either let or const before declaration will cause an Reference Error.
 





### Array Function
An arrow function expression has a shorter syntax that function expression and doesn't bind it's own this, arguments, super and new.target