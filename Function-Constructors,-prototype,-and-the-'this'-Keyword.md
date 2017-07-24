## Review - Basic Syntax of a Function

Consider the following block of code:

     1 function test() {
     2   console.log("Hello Coursera!");
     3 }
     4 test();'
     5 

Brief annotation:

* Line 1: Declares the function called `test` with no arguments
* Line 2: Indicates that the action taken by the function `test` will be to output the remark `"Hello Coursera!"` to the console log.
* Line 4: Executes the function `test`

## About Function Constructors

Consider the following block of code:

     2 function Circle (radius) {
     3   this.radius = radius;
     4 }
     5 
     6 var myCircle = new Circle(10);
     7 console.log(myCircle);

Annotation of above:

* Line 2: Declares a function named `Circle` and assigns one argument, `radius`. By convention of capitalizing the function (NOT a syntax requirement), we know that `Circle` is intended to be a constructor.
*  
