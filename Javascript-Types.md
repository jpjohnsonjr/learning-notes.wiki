## What is a type?

* Particular data structure
* Each language defines some built-in types
* Can be used to build other data structures

## Built-in Javascript types

There are seven -- six primitive, one object.

### Object type in Javascript

In Javascript, an object is a collection of name / value pairs. Example of a "Person Object":

    firstName: "Yaakov",
    lastName:  "Chaikin",
    social: {
              linkedin : "yaakovchaikin",
              twitter: "yaakovchaikin",
              facebook: "CourseraWebDev"
            }

Above, `firstName` is the name and `"Yaakov"` is the value. Value does not have to be a single value, but can also be a nested object. Example is the list of social media handles above.

### Primitive types

These are the 6:

* **Boolean**: Can have only two values, `true` or `false` (which are reserved keywords in Javascript)
* **Undefined**: Signifies that no values has ever been set. Every Javascript variable gets this value when it has been defined but not yet assigned a value.
* **Null**: Lack of value (as opposed to undefined). OK to set a variable to `null` value
* **Number**: Only numeric type in Javascript; always represented 'under the hood' as a double-precision 65-bit floating point. Javascript has no integer datatype; integers just represented as doubles.
* **String**: Sequence of characters used to represent text. can be defined using either single or double quotes.
* **Symbol**: Not covered in this course. Not widely supported.


Represent a _single, immutable_ value. Meaning:

* It's not an object 
* Once it's set, it cannot be changed -- becomes read-only. Can create another value based on an existing value but the old value remains in a different memory space.

** Code example

Comes from the `examples\Lecture42` folder:

     1 // should be undefined
     2 var x;
     3 console.log(x);

Starts off w/ no value assigned for `var x`, therefore it will show up as `undefined` in the console. To test whether `x` is undefined, added to code:

     4 
     5 if (x == undefined) {
     6   console.log("x is undefined"):
     7 } 
     8

The message `"x is undefined"` appears in the Javascirpt console.

Added this to code:

     9 x = 5;
    10 if (x == undefined) { 
    11   console.log("x is undefined");
    12 }
    13 else { 
    14   console.log("x has been defined");

In Javascript `undefined` is different from `not defined`. An `undefined` variable has been declared and memory has been allocated to it but no value has been assigned to it. But `not defined` means it hasn't even been declared, which will result in an error in the browser console. 




