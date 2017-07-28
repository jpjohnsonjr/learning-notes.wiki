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
* Line 3: Declares that the `radius` property of the current object is the same as `radius`.
* Line 6: Declares a variable called `myCircle` that is an instance of the function `Circle` and says its radius value is `10`.
* Line 7: Outputs the value of `myCircle` to the console. That output looks like this: `Circle {radius: 10}`

### Adding Methods

In Javascript, methods are functions that are set on properties of objects. Here is an extension of the example above:

     2 function Circle (radius) {
     3   this.radius = radius;
     4
     5   this.getArea = 
     6     function() {
     7       return Math.PI * Math.pow(this.radius, 2);
     8     }
     9 }
    10 
    11 var myCircle = new Circle(10);
    12 console.log(myCircle.getArea());

Annotation of above:

* Line 5 creates a function that is a property of Circle called called `getArea`
* Line 6 defines `getArea` as a function
* Line 7 calculates getArea by returning the method `Math.PI` times the value of `this.radius` squared (using the method `Math.pow` -- the second argument is an exponent, so in this case `2`.

Problem with this approach: It's OK that each instance of `Circle` will have its own radius, because that's the nature of a circle, but this function will make the code perhaps unnecessarily complex because each new instance of `Circle` will create its own `this.getArea`.

Here's a solution:

     2 function Circle (radius) {
     3   this.radius = radius;
     4 }
     5 Circle.prototype.getArea = 
     6   function() {
     7     return Math.PI * Math.pow(this.radius, 2);
     8   }
     9 }
    10 
    11 var myCircle = new Circle(10);
    12 console.log(myCircle.getArea());

Lines 5-7 create a property that is going to be present on every single instance of the object by creating a prototype. 
