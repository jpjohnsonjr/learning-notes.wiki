## Variables

Always declared with `var`. No types are declared in Javascript because it is a "dynamically typed language," meaning that the Javascript engine figures out the type of variable at run-time. The same variable can hold different types during the life of the execution. Can start out to be string, then be an integer, and so on.

## Function

Declared as follows, for example:

    function a () {
      ...
    }

Defining a function name is similar to defining a variable whose value is a function. Could for example declare the same function above as

    var a = function () {...}


**Defining a function:**

    function a () {...}

**Executing (invoking) a function:**

    a();

**Defining arguments to be passed to a Javascript function:**

Example:

    function compare (x, y) {
      return x > y;
    }

Explanation:

_1_ `function compare (x, y) {...}`  
_2_ `var a = compare(4, 5);`   
_3_ `compare(4, "a");`  
_4_ `compare();`  

* In Line 1 above, function `compare` is defined with arguments `x` and `y`. 
* In Line 2, we are invoking (or executing) the function `compare` and passing to it the arguments `4` and `5`. The result is stored in the variable `a`.
* In Line 3, executing the `compare` function but not storing the result anywhere. Perfectly legal. Also legal to pass `a` as a second argument rather than a number. May not make sense logically but is legal syntax.
* Line 4 demonstrates another principle: The `compare` function may be called without any arguments at all and it is also perfectly legal.

## Scope

Two scopes: Global and Functional (a.k.a., lexical)

Lexical in this case means it depends on where something is physically defined. In Javascript, functions signify a new scope rather than simply curly braces. 

### Global Scope

Characteristics:

* Variables and functions defined here are available everywhere.

### Function (a.k.a., lexical)

Characteristics:

* Variables and functions definied here are only available within this function.
* functions can be defined within functions

## Scope Chain

Significance:

* In Javascript, everything is exected in an _Execution Context_
* Function invocation creates a new _Execution Context_
* Each _Execution Context_ has:
  * Its own _Variable Environment_
  * Special `this` object (to be discussed in a later lecture)
  * Gets reference to its _Outer Environment_, meaning the environment in which this particular function is defined
* Global scope does not have an _Outer Environment_ because it's the most outer environment that there is

How it works

* Referenced (not definied) variables will be searched for in its current scope first.
* If not found, the Outer Reference will be searched.
* If not found the Outer Reference's Outer Reference will be searched, etc. 
* This will keep going until the Global scope.
* If not found in the Global scope, the variable is undefined.

Variable `undefined` just means "not found."

Take for example:

    var x = 2;
    A();

* First line just defines variable `x` and assigns a value of `2`.
* Second line executes function A. Function A, meanwhile, is defined in global scope as follows:

    var x = 5;
    B();

Within function A, function B is called, and all it does is print out to console the value of `x`:

    console.log(x);

What will be printed to the console? `x=5`? or `x=2`? Will be `x = 2` from global scope because what actually matters is the outer reference. It does not matter where a particular function is executed. What matters for resolving scope of a variable is where it is physically defined. 

## Concrete Example

The following can be found in the Lecture 41 Examples folder. 

     1 var message = "in global";
     2 console.log("global: message =" + message);
     3 
     4 var a = function () {
     5   var message = "inside a";
     6   console.log("a: message = " + message);
     7   b();
     8 }
     9
    10 function b () {
    11   console.log("b: message = " + message();
    12 }
    13
    14 a();

The code block above:

* Defines the variable `message` in the global scope and assigns it a value of string `"in global"`
* It then "consoles the variable out" -- that is, makes it visible in the console
* Defines a function and stores it in variable `a` with value `"inside a"`
* Outputs `a` also to the console
* Calls `b` also from inside `a` and defines it within the global scope. Does not define a message for `b`, but rather takes it from the global scope (i.e, takes it from the variable `message`).

In the console, typing `this` will show where the displayed variable is coming from. So, for the code block above, it will show:

    global: message = "in global"      script.js:2
    a: message = inside a              script.js:6
    b: message = in global             script.js:11

 What if the block above were changed so that `function b` were defined within `function a`? That is, as follows: 

     1 var message = "in global";
     2 console.log("global: message =" + message);
     3 
     4 var a = function () {
     5   var message = "inside a";
     6   console.log("a: message = " + message);
     7
     8   function b () {
     9     console.log("b: message = " + message();
    10   }
    11   
    12   b();
    13 }
    14
    15
    16
    17 a();

This causes `b`'s outer reference scope to be `a`. Causes this output:

    global: message = "in global"      script.js:2
    a: message = inside a              script.js:6
    b: message = inside a              script.js:9

