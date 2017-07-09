## About Objects
For review, an object is a collection of name / value pairs.

## Example

Take the following code:

     2 var company = new Object(); 
     3 company.name = "Facebook";
     4 console.log(company);

This creates a variable called "company" and sets its type to Object. In Javascript, when an property is created that doesn't exist yet, setting a value makes it exist. For example, lines 3-4 above will cause `Object {name: "Facebook"} script.js:4` to output to the console.

The following is a rather verbose way to create an object:

     2 var company = new Object(); 
     3 company.name = "Facebook";
     4 console.ceo = new Object();
     5 company.ceo.firstName = "Mark";
     6 company.ceo.favColor = "blue";
     7
     8 console.log(company);
     9 console.log("Company CEO name is: "
    10   + company.ceo.firstName);
    11 
    12 console.log(company["name"]);
    13 var stockPropName = "stock of company";
    14 company[stockPropName] = 110;
    15
    16 console.log("Stock price is " + 
    17   company[stockPropName]);


