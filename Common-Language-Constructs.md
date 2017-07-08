## Concatenation

Take this sample code:

     1 // ***** String concatenation
     2 var string = "Hello";
     3 string += " World";
     4 console.log(string + "!");

* Line 2 declares the variable `string` and sets the value as `"Hello"`.
* Line 3 adds to that string the value `" World"`. Note that the operation `string +=` is equivalent to `string = string + " World"`
* Line 4 concatenates in the output without changing the value of the declared variable.

## Math operators

Standard as in most programming languages: `+`,`-`,`*`,`/`. Precedence of parentheses also applies. For example, `console.log((5 + 4) / 3);` will output the value `3` to the console.

An operation such as `console.log(undefined / 5);` will yield the output `NaN` to the console, which stands for "not a number". This would usually be an indication of a bug -- something that was supposed to be passed along but was not. 

## Equality

Take the following sample code:

    22 var x = 4, y = 4;
    23 if (x == y) {
    24   console.log("x=4 is equal to y=4);
    25 }
    26 
    27 x = "4";
    28 if (x== y) {
    29   console.log("x='4' is equal to y=4");
    30 }

Note shortcut in Line 22, declaring two variables at the same time. 



 



