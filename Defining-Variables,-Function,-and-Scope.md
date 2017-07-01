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

