## About the DOM

DOM stands for Document Object Model. The document object represents the entire HTML document. The object called `Window`, among other things, contains a document object. The document property in the console contains the entire HTML page. 

This is the stepping stone for being able to get at individual elements in the web page. One of the central capabilities of the document object is the ability to manipulate by element in the HTML page.

## Example

Take for example the following html code:

     1 <!doctype html>
     2 <html lang="en">
     3   <head>
     4     <meta charset="utf-8">
     5   <script src="js/script.js"></script>
     6   </head>
     7 <body>
     8   <h1 id="title">Lecture 53</h1>
     9 
    10   <p>
    11     Say hello to 
    12     <input id="name" type="text"> 
    13     <button>Say it!</button>
    14   </p>
    15 
    16 
    17   <div id="content"></div>
    18 </body>
    19 </html>
    20
 
The `script.js` file contains the code `console.log(document.getElementById("title"));`. In order for it to return the contents of the element with ID `title`, the `<script` code needs to appear at the end of the document -- so, moved to right before `</body>` tag in the example above. Otherwise, it will return `null` to the console as it the `<h1>` element with ID `title` doesn't actually exist yet at the point at which it is declared. 

## Using DOM to Manipulate the Page

Take the following simple example; here's an excerpt from the HTML page above:

     9 <p>
    10   Say Hello to
    11   <input id="name" type="text">
    12   <button onclick="sayHello();">
    13      Say it!
    14   </button>
    15 </p>
    16 
    17 
    18 <div id="content"></div>

Ultimate goal is for the web page itself to output `"Hello " + name`. How to do that, using the following snip it of Javascript:

     5 function sayHello(); {
     6  var name = 
     7   document.getElementById("name").value;
     8   var message = "Hello " + name + "!";
     9 
    10  document 
    11    .getElementById("content")
    12    .textContent = message;
    13 }

What's going on above? 

* **Line 6** of the Javascript file creates variable `name`
* **Line 7** of the Javascript file assigns variable `name` the value found in the HTML element with ID `name`, which is a user-defined via a text entry control created in **Line 11** of the HTML file
* **Line 8** of the Javascript file creates variable `message` and assigns it the concatenated value of `"Hello` + name + "!"`
* **Line 10** of the Javascript file calls the document object
* **Line 11** of the Javascript file finds the element in the HTML file with ID `content`, which is the `<div>` element in **Line 18** of the HTML file
* **Line 12** of the Javascript file inserts the value of the variable `message` in this `<div>` tag. Changing this line to `.innerHTML = message` will render any HTML tags in the script, so if the value in **Line 8** is revised to `<h2>Hello " + name + "!</h2>`, the output will render as an H2.

