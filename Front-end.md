# Week 1: Progressive Enhancement Findings
Progressive Enhancement is the principle of starting with a rock-solid foundation and then adding enhancements to it if you know certain visiting user-agents can handle the improved experience. You start with a website without too many features and add-ons, it's plane and simple and works for everyone. With progressive Enhancement you upgrade your website or application over time by adding features and add-ons that help a user in making use of the website. Mean while you make sure the website is accessible for everyone and no matter what browser is used, the website will be working correctly.

[Progressive Enhancement (smashingmagazine)](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)

[Progressive Enhancement (MDN Web Docs)](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)
# Week 2: Code plan

The design of my feature is all about getting someone's steamID and requesting specific data from the steamAPI. This is all needed to match people based on the games they play.  
![Codeplan](https://user-images.githubusercontent.com/26056259/109855678-dfe19000-7c58-11eb-8d32-03ebe32ac891.png)

### HTML
HTML is the blueprint of a website, in this case the HTML will structure form, input and text elements. 
On the second page, the user sees the results of them entering their steamID or logging in via steam. 
Within the HTML code, I will use templating with EJS to fetch profile information from the steamAPI.

### CSS 
The application has to be both functional on mobile and desktop, modern techniques focus on a mobile-first mindset where we build an application and code it in a specific way so that it's just as functional and good looking on desktop. CSS will do most of the centering of elements and make the forms and inputs look a lot better with custom borders/paddings/margins. 

### JS
Most of the Javascript will be back-end, however on the profile page I will use Javascript templating to display a user's profile information. 
 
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

# Week 3 Hoisting and Closures
### Hoisting
Hoisting is Javascripts default behavior of moving all declarations to the top of the script and or function. 
This means you can declare values before or after a function and it will not impact the script because of hoisting. 

This is the case with ```var``` but let for example will be moved up to the top of the script but not initialized and ```const``` will return a syntax error and not run the script at all. 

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


