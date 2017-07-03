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




