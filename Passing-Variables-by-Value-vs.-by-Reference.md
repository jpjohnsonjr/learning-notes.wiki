## About

What does it mean to "pass a variable by value"?

> Given b=a, passing / copying by variable means changing the value in b does not change the value stored in a and vice versa

That is, if the the value of b is changed after the original value was copied to a, a stays the way it was before b was changed.

What does it mean to "pass a value by reference"?

> Given b=a, passing / copying by reference means changing copied value in b does affect the value stored in a and vice versa.

_In Javascript, primitives are passed by value, objects are passed by reference._

## Examples

Take for example the following code snip-its:

    var a = 7;
    var b = a;


    var a = {x: 7};
    var b = a;