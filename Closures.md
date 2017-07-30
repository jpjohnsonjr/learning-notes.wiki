## About

Consider the following block of code:

     2 function makeMultiplier (multiplier) { 
     3   
     4   function b() { 
     5     console.log("Multiplier is: " + multiplier);
     6   }
     7   b();
     8 
     9
    10   return ( 
    11       function (x) {
    12          return multiplier * x;
    13
    14
    15       );
    16  }
    17
    18  var doubleAll = makeMultiplier(2); 
    19  console.log(doubleAll(10));
    20

Here's what's going on:

* **Line 2** declares a function called `makeMultiplier` with one argument called `multiplier`.
* **Line 4** creates function `b` within function `makeMultiplier`; it simply outputs to the console the string `Multiplier is` and concatenates it with the value of `multiplier`.
* **Lines 10-12** return the result of function `x`, which is the product of the value of `multiplier` and `x`.
* **Line 18** declares the variable `doubleAll` and sets its value to that of `makeMultiplier` with an argument value of `2`.
* **Line 19** outputs to the console the value of the variable `doubleAll` which carries one argument of `10` in the place where `makeMultiplier` is, leading to a result of `20`.

This works because, when a function is executed, it gets:

1. Its own execution environment, isolated from everything else. Then:
2. Its own `this` variable, and
3. A reference to its outer lexical environment.

This is an example of a Javascript closure.
