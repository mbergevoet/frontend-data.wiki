# What makes functional programming

The fundamental thing about functional programming is separating parts of logic into reusable functions. By following this principle can save yourself in lot of time in the future. Because if you write your functions in a non-specific way you are able to reuse the code you already wrote before. And on top of that you make your code a whole lot more readable for others. The flow of the code is easier to follow. 

# Best practices

It is often prefered by developers to have a sort of _builder function_ in the beginning of their code. This builder function envokes other functions (which are declared underneath that builder function and are being hoisted to the builder function) and combines everything. By doing this you avoid declaring and writing all your code in the global scope. Only important variables that are used by all the other functions are declared at the top of the code in the global scope. This way your code is much cleaner looking and others can understand it better.<br>
<br>
To further make code more readable and understandable for others is to use _pure functions_. A pure function is a function that always returns the same thing no matter as what is put in. It also has no further side effects for the value it returns. See code below for better understanding
```js
1.  // pure
2.  function getSquare(x) {
3.     return x * x;
4.  }
5.  
6.  // impure
7.  function getSquare(items) {
8.    var len = items.length;
9.    for (var i = 0; i < len; i++) {
10.     items[i] = items[i] * items[i];
11.   }
12.   return items;
13. }
```
# `.map()` & `.filter()`
I have to use these functions in my Functionl Programming code. These functions can transfrom arrays. To be more specific, with `.map()` you change the existing entries in an array. This can be done using _method chaining_ like in the example below from my survey data cleaning.
```js
const eyeColors = surveyAnswer.map(answer => answer[colomnNameOne]
        .toUpperCase()
        .replace("#", "")
        .replace(" ", "")
        .replace("BRUIN", brownHex)
        .replace("LICHTBLAUW", lightBlueHex)
        .replace("BLAUW", blueHex)
        .replace("GROEN", greenHex)
```
With `.filter()` it only returns entries with a given specification. Let's say you only want the entries with a certain id, you can use `.filter()` to get only those entries. See the example below.
```js
const correctHexValues = eyeColors.filter(color => color.length == 6)
```

# Sources
Robb, J. (2020, februari 27th ). Principles of Functional Programming. Viewed on november 10th 2020, van https://dev.to/jamesrweb/principles-of-functional-programming-4b7c