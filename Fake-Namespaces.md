## Problem

Consider the following scenario:

* An HTML file references three Javascript files, `script1.js`, `script2.js`, and `app.js`.
* Both `script1.js` and `script2.js` declare a variable called `name` -- However, they assign it different values File `script1.js` assigns the String `Yaakov` to `name`, while `script 2.js` assigns the value `John`.
* By the time `app.js` calls the functions that include this variable, the memory space for `name` has been overwritten with the second value, `John`.

**Solution: Namespaces** (or, rather, "fake namespaces", as Javascript doesn't really have namespaces)

## Solution

Consider the following code:

     1 var johnGreeter = {}
     2 johnGreeter.name = "John";
     3 johnGreeter.sayHi = function () {
     4   console.log ("Hi " + johnGreeter.name):
     5 }

Here's what's going on above:

* **Line 1** declares and empty object called `johnGreeter`. The same is done in the "Yaakov" file.
* **Line 2** creates a property of `johnGreeter` called `.name` and sets the value to `John`. The same is done in the "Yaakov" file (`yaakovGreeter.name = "Yaakov"`)
* **Line 3** declares a function that simply outputs to the console the phrase `Hi John`.

## Alternative - Immediately Invoked Function Expression (IIFE)

Here's an example:

     6 (function () {
     7   console.log("Hello Coursera!");
     8 })();
     
See Lecture 52 sample js files for detailed examples.
