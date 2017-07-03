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

Represent a _single, immutable_ value. Meaning:

* It's not an object 
* Once it's set, it cannot be changed -- becomes read-only. Can create another value based on an existing value but the old value remains in a different memory space.



