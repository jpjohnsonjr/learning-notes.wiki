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


     