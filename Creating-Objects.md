## About Objects
For review, an object is a collection of name / value pairs.

## Creating Objects Using 'new Object()' Syntax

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

Line 8 outputs to console: `Object {name: "Facebook", ceo: Object}` because:

* Line 2 creates the variable `company` and defines it as `new Object();`
* Line 3 defines the `name` as "Facebook".
* Line 4 creates a new property of `company` called `ceo` and defines it as `new Object();`

Line 9 outputs to console: `Company CEO name is Mark` because

* Line 5 creates a property of `company.ceo` called `firstName` and assigns the value "Mark".

Line 12 outputs to console: `Facebook` because it calls the object of `company` and the property of `name`.

Line 16 outputs to console: `Stock price is: 110` because Line 13 creates `var stockPropName` and then Line 14 defines the value of `company[stockPropName]` as 110.

## Creating Objects Using Object Literal Syntax

The following syntax creates an object in a simpler (better way):

    20 var facebook = { 
    21   name: "Facebook",
    22   ceo: {
    23     firstName: "Mark",
    24     favColor: "blue"
    25   },
    26   $stock: 110
    27 };
    28
    29 console.log(facebook);

Could also replace line 26 with `"stock of company": 110`.




