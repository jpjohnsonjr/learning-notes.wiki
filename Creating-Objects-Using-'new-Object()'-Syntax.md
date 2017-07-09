## About Objects
For review, an object is a collection of name / value pairs.

## Example

Take the following code:

     2 var company = new Object(); 
     3 company.name = "Facebook";
     4 console.log(company);

This creates a variable called "company" and sets its type to Object. In Javascript, when an property is created that doesn't exist yet, setting a value makes it exist. For example, lines 3-4 above will cause `Object {name: "Facebook"} script.js:4` to output to the console.

