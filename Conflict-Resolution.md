## Concepts in Cascading Algorithms

* **Origin (or Origin Precedence)** 
* **Merge**
* **Inheritance**
* **Specificity**

### Origin
When in conflict, the last declaration wins. 

### Merge
For external CSS, declared at the spot where it's linked to. When not in conflict, declarations merge. 

### Inheritance
DOM Tree - Document Object Model. 

    Body - _x_
      element - _xy_
        element - _xy_
        element - _xy_
      element - _x_
      element - _x_

If a property is specified on an element, every child element will inherit that property. In the example tree above, every child of body carries property _x_, but only children of the first element in the tree also carry property _y_.