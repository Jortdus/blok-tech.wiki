## Code editors

| Visual Studio Code | Atom |brackets |
| :-------------:|:-------------:| :-----:|
| Lots of build in features| Bare bones |Lots of build in features|
|[Visual Studio Code](https://code.visualstudio.com/)|[Atom](https://atom.io/)|[Brackets](http://brackets.io/)|
|5.000+ extensions|9071 extensions|5.000+ extensions|

## Personal choice in code editor
Ever since I started coding, I was using Atom. A simple code editor with not too many features. 
I quickly switched to Visual Studio Code after finding the interface and the easy to use extension system, was superior over atoms "package" system. 

***

![image](https://user-images.githubusercontent.com/26056259/113927549-ed58df80-97ed-11eb-99a8-7e320e45a502.png)

I use the Dark+ Color theme, it's a dark theme so very calming on your eyes and makes reading  very easy

***

![image](https://user-images.githubusercontent.com/26056259/113927610-ffd31900-97ed-11eb-91d7-76082122a8c0.png)

## Linter

Linters are all about making coding easier for you, they make sure you don't make small errors in your code and make sure to attend you to any mistakes or bugs in your code. 

While in programming Javascript I like to use ESLint. ESLint is an Visual Studio Code extension with close to 14 million downloads.

Even though I have only ever used ESLint I decided to take a look at JSHint. A linter very similar to ESLint. Even though JSHint only has around 1.8 million downloads, it's very similar to ESLint. The only problem you will have while using ESHint is that it does not support React code at this moment and ESLint does. In my opinion ESLint is the superior linter in the Javascript world. 

## Formatters / Beautify
A consistent visualization of your code is important, making sure your code is readable and logical requires a form of standardization of spacings and enters of your code. This applies to basically all scripting and programming languages.  

### Some code before formatting with Beautify

```javascript
login.get('/login', (req, res) => {
    const {error} = req.query
    if (error && error === 'No match') { res.render('layouts/login', {message: 'User not found'}) 
    return}
    res.render('layouts/login', {message: ''})})
```

### After formatting with Beautify

```javascript
login.get('/login', (req, res) => {
    const {
        error
    } = req.query
    if (error && error === 'No match') {
        res.render('layouts/login', {
            message: 'User not found'
        })
        return
    }
    res.render('layouts/login', {
        message: ''
    })
})
```
 
As you can see the code is spread out more and functions and declarations are easier to distinguish from each other.

## Other formatters
Besides Beautify that I like to use, people will often use [Prettier](https://prettier.io/) as well. Beautify and Prettier are honestly mostly the same in functionality.