## Procedures

* **Step 1**: Wrap entire contents of script.js inside of an IIFE file. See Lecture 52 Part 2 for details. **DONE**
* **Step 2**: Wrap entire contents of SpeakHellow.js inside of an IIFE. **DONE**
* **Step 3**: Create an object, called 'helloSpeaker' to which you will attach the "speak" method and which you will expose to the global context. See Lecture 52, part 1, var helloSpeaker **TWO DRAFTS**
* **Step 4**: Rewrite the 'speak' function such that it is attached to the helloSpeaker object instead of being a standalone function. **TWO DRAFTS**
* **Step 5**: Expose the 'helloSpeaker' object to the global scope. Name it 'helloSpeaker' on the global scope as well. See Lecture 52, Part 2. **DONE I _THINK_**
* **Step 6**: Wrap the entire contents of SpeakGoodbye.js inside of an IIFE. **DONE**
* **Step 7**: Create an object called 'byeSpeaker' (see Step 3 above) **DONE**
* **Step 8**: Rewrite the 'speak function (see Step 4 above) **DONE**
* **Step 9**: Expose the 'byeSpeaker' object to the global scope. (see Step 5 above) **DONE**
* **Step 10**: Loop over the names array and say either 'Hello' or 'Good Bye' using the speak method or either helloSpeaker's or bySpeaker's 'speak' method. **DONE**

## Step-by-Step: What's going on?

Assuming the files execute in order, here's what's in my finished blocks:

| File and Line Number | Code | Description |
| ---- | ---- | ---- |
| index.html Lines 6-8 | `<script> var names = [] </script>` | Uses in-file javascript to declares an array with variable name `names` directly into the HTML file. |
| index.html Line 9 | `<script src="SpeakHello.js"></script>` | Calls the file `SpeakHello.js" into memory |
| SpeakHello.js Lines 21, 31 | `function (window) { ...  })(window); ` | Wraps the entire script in an "Immediately Invoked Function Expression (IIFE)" |
| SpeakHello.js Line 22 | `var helloSpeaker = {}`; | Creates an object literal out of a variable called `helloSpeaker` |
