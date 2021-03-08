# Week 3 Scope & Context
The Javascript scope and context is all about the concept surrounding nesting variables and how they react within or outside the scopes. 
### Example

```js
var apple = 1;

function example() {
    var apple = 2; 
    console.log(apple);
}

console.log(apple);
example();
```

In this example you see a global scope variable called "apple" with the value of 1, if you console.log this at the bottom of your code it will log "1". However if you have a function where you define apple as "2", calling that function will return "2". But because the redefining of "apple" is in a function, outside of the global scope, calling upon the "apple" variable will still return "1".

Context or This is a function within Javascript referring to the object which it is scoped in, if it's in a global context, This refers to the global object and this changes depending on the context of the scope wherein This is used. 

```js
function foo() {
  return this;
}


foo();
```

This will return the global object which in this case is window.

```js
function foo() {
  'use strict';
  return this;
}


foo();
```

However if you use 'user strict';, this will return as undefined because this won't default to the global object automatically. 


this - JavaScript | MDN. (n.d.). MDN Web Docs. Retrieved March 6, 2021, from [MDN Web Docs ](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)