### Hoisting
Hoisting is Javascripts default behavior of moving all declarations to the top of the script and or function. 
This means you can declare values before or after a function and it will not impact the script because of hoisting. 

This is the case with ```var``` but let for example will be moved up to the top of the script but not initialized and ```const``` will return a syntax error and not run the script at all. 

```javascript
console.log(foo)
var foo = "bar" 
``` 

Even though we call upon var foo before its declaration in a top to bottom order, Javascript will move the declaration to the top of the file. 
In this case the console.log would return undefined, "foo" exists but the value has not been initialized yet. 

```javascript
console.log(foo)
let foo = "bar" 
``` 

However when you decide to use a let, it works a little different. a let declaration will **not** be moved to the top of a file.
The console.log would return a ReferenceError.

JavaScript Hoisting. (n.d.). W3schools. Retrieved March 6, 2021, from [w3schools](https://www.w3schools.com/js/js_hoisting.asp)
### Closures
A Closure is a function that has access to outer function's variables, the function looks for a given variable inside its own function and if the function doesn't find the variable, it will move outside its own scope to find the variable used in the function itself. 

```js
var foo = 3

function countUp() {
  var bar = 2;
  return foo + bar;
}

console.log(countUp())
```

This will return 5 even though variable foo is not even scoped inside the function. This is what we call a closure or in other words, a closure gives you access to an outer function’s scope from an inner function. 

techsith. (2015, November 18). Javascript Closure tutorial ( Closures Explained ) [Video]. YouTube. https://www.youtube.com/watch?v=71AtaJpJHw0
Closures - JavaScript | MDN. (n.d.). MDN Web Docs. Retrieved March 7, 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures