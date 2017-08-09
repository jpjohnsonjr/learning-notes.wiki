## About the DOM

DOM stands for Document Object Model. The document object represents the entire HTML document. The object called `Window`, among other things, contains a document object. The document property in the console contains the entire HTML page. 

This is the stepping stone for being able to get at individual elements in the web page. One of the central capabilities of the document object is the ability to manipulate by element in the HTML page.

## Example

Take for example the following html code:

     1 <!doctype html>
     2 <html lang="en">
     3   <head>
     4     <meta charset="utf-8">
     5   </head>
     6 <body>
     7   <h1 id="title">Lecture 53</h1>
     8 
     9   <p>
    10     Say hello to 
    11     <input id="name" type="text"> 
    12     <button>Say it!</button>
    13   </p>
    14 
    15 
    16   <div id="content"></div>
    17 </body>
    18 </html>
    19

  

