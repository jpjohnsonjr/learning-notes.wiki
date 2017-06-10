# Methods of Combining
## Element with Class Selector

    p.big {
      font-size: 20px;
    }

Ensure no space in `p.big`.

Application

    <p class="big"> ... </p>
    <div class="big"> ... </div>

The `20px` rule will apply only to `<p>` elements and not to the `<div>` elements in the example above.

## Child Selector

Example:

    article > p {
      color: blue;
    }

Read from right to left. We are targeting in this example every `<p>` element that is a child of an `<article>` element. So for example:

    <article> ...
      <p> ... </p>
    </article>
    ...
    <p> ... </p>
    <article> ...
      <div><p> ... </p></div>
    </article>

Blue styling will be applied in this example to text within the first `<p>` tags.