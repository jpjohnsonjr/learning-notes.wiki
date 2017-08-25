## Intro
One common type of event is the "on*" event, i.e., `onclick` (perform this event upon receiving mouseclick); `onkeydown` (perform this event upon receiving keystroke); `onblur` (perform this event when focus is moved away).

Also, consoling `this` will reveal that the function is pointing to the window object because it is being executed in the global context.

## Unobtrusive Event Binding

So called because the HTML document doesn't really need to know anything about the javascript. The following code is then inserted in the Javascript:

    document.querySelector("button")
      .addEventListener("click", sayHello);





