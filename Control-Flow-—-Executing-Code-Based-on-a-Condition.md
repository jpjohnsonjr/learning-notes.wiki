Lines of code between curly braces are called _blocks_. `if`/`else` statements will have two blocks. The variable that is being checked is called the _condition_. 

Example:

Following variables declared:

    let userName = ''; // can be populated with name or left blank
    let knowsJavaScript = true;

The following string would be strung together in once snipit of code. The following outputs if `knowsJavaScript` is `true` and `userName` has a value:

    if (knowsJavaScript && userName) { 
      console.log('Great, ' + userName + '! Get ready to practice your JavaScript!');

(`...`)

The following outputs if `knowsJavaScript` is `true` and `userName` has no value:

    } else if (knowsJavaScript) { 
      console.log('Great! Get ready to practice your JavaScript!'); 

(`...`)

The following outputs if `userName` has a value and `knowsJavaScript` is `false`:

    } else if (userName) { 
      console.log('Great, ' + userName + '! Get ready to learn something new!');

(`...`)

The following outputs if `userName` has no value and `knowsJavaScript` is `false`:

    } else {
      console.log('Great! Get ready to learn something new!');
    }

### Truthiness of Variables

All variables and conditions have a "truthy" or "falsy" value. "All variables that have been created and set are truthy (and will evaluate to try if they are the condition of a control flow statement) unless they contain" one of seven values:

* `false`
* `0` and `-0`
* `""` and `''` (empty strings)
* `null`
* `undefined`
* `NaN` (Not a Number)
* `document.all`

For example, in the following control flow statement, one statement will output if `wordCount` has a value, the other if it is set to 0.

    let wordCount = 10;
   
    if (wordCount) { 
      console.log("Great! You've started your work!");
    } else { 
      console.log('Better get to work!');
    }

#### The NOT operator (`!`)

Control flow statements can be executed based on a condition of `true` but also `false`. For example, `if (isRaining) ...` will perform the `if` operation if the "truthy" condition of `isRaining` is encountered and otherwise perform the `else` operation. In contrast, `if(!isRaining) ...` will perform the `if` operation if the _"falsy"_ condition is encountered and otherwise perform the `else` operation. 

### Comparison Operators

The following operators evaluate to either `true` or `false`:

* Less than: `<`
* Less than or equal to: `<=`
* Greater than: `>`
* Greater than or equal to: `>=`

Example:

    let hungerLevel = 10;
    if (hungerLevel > 7) { 
      console.log('Time to eat!');
    } else { 
      console.log('We can eat later!');
    }


     