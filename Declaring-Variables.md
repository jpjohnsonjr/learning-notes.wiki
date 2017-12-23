## `const` and `let`

There are two basic ways to declare variables:

**`const`** &mdash; Short for constant, a JavaScript _keyword_ that creates a new variable with a value that cannot change. The typical naming convention for constants is `myName`. This is known as _camelCasing_ because the capital letters look like camel humps. A declaration might look like this:

    const myName = 'Arya';
    console.log(myName);

The `=` is the _assignment operator_. The variable value is `Arya` in this case. Other examples:

    const entree = 'Enchiladas';
    const price = 12;

**`let`** &mdash; Creates a new variable with a value that can be changed. 

Example: The following will throw an error message:

    const entree = 'Enchiladas';
    entree = 'Tacos';

This will return the error `TypeError: Assignment to constant variable'. The following would not:

    let meal = `Enchiladas`
    console.log(meal);
    meal = `Tacos`;
    console.log(meal);

### Setting a Boolean Value

Examples:

* `let changeMe = true;`
* `changeMe = false;`





