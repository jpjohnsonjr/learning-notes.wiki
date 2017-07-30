## About

Consider the following block of code:

     2 function makeMultiplier (multiplier) { 
     3   
     4   function b() { 
     5     console.log("Multiplier is: " + multiplier);
     6   }
     7   b();
     8 
     9
    10   return ( 
    11       function (x) {
    12          return multiplier * x;
    13
    14
    15       );
    16  }
    17
    18  var doubleAll = makeMultiplier(2); 
    19  console.log(doubleAll(10));
    20

