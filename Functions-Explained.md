## About 
Functions are "first-class data types." That means, anything that can be done with a variable or object can also be done with a function. That means, for example: 

* Can be passed
* Can be assigned to a variable
* Can be passed as an argument to another function
* Can return it as a result from a function

Functions are regular objects in Javascript. 

## Examples
Because functions are objects, should be possible to set properties on them. Take for example the following code:

     3 function multiply(x, y) {
     4   return x * y;
     5 }
     6 console.log(multiply(5, 3));
     7 multiply.version = "v.1.0.0";
     8 console.log(multiply.version);

This will output the following to the console:

     15         script.js:6
     v.1.0.0    script.js:8

Here's an this extension of the code:

    11 function(makeMultiplier(mutiplier) {
    12   var myFunc = function (x) {
    13     return.multiplier * x;
    14   };
    15
    16 return myFunc;
    17 }
    18 
    19 var multiplyBy3 = makeMultiplier(3);
    20 console.log(multiplyBy3(10));
    21 var doubleAll = makeMultiplier(2);
    22 console.log(doubleAll(100));
    23
    24
    25
    26 // Passing function as arguments
    27 function doOperationOn(x, operation) {
    28    return operation(x);
    29 }
    30
    31 var result = doOperationOn(5, multiplyBy3);
    32 console.log(result);
    33 result = doOperationOn(100, doubleAll);
    34 console.log(result);

Explained

* Line 11 




