## Common styling commands

---
### _font-family_

Start with the desired specific font, then a common generic version, followed by the characteristic. For example:

    p {
      font-family: "Times New Roman", Times, serif;
    }

This means: "Prefer 'Times New Roman"; if not available, use something from the Times family; if that's not available, at least use a serif font.

---
### _color_

While most of the examples in the course so far use literal names, may be better to use hexidecimal values, i.e.:

    color: #0000ff

List of color codes is available on [[CSS References]] page.

---
### _font-style_

Most commonly, this is whether the font is italic or normal, i.e., 

    font-style: italic;


---
### _font-weight_

Used to make the text bold or not. Can be specified w/ weights of 0-900, but is most commonly just expressed as:

    font-weight: bold;






