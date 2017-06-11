## Concepts in Cascading Algorithm

Provides precise control over targeting content while allowing maximum re-use of styles across website. Key concepts:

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

    Body - x
      element - xy
        element - xy
        element - xy
      element - x
      element - x

If a property is specified on an element, every child element will inherit that property. In the example tree above, every child of body carries property _x_, but only children of the first element in the tree also carry property _y_.

### Specificity
The most specific selector combination wins. Can by thought of as a "score", arranging four types of properties out, left to right:

<table>
 <thead>
  <tr>
   <th>Code Example</th>
   <th>Style="..."</th>
   <th>ID</th>
   <th>Class, pseudo-class, attribute</th>
   <th>No. of elements</th>
   <th>Comments</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>
     h2 style="color: green;"
   </td>
   <td>1</td>
   <td>0</td>
   <td>0</td>
   <td>0</td>
   <td>Gets highest-possible score because specifying the CSS style directly on the element generally overrides everything else.</td>
  </tr>
   <td>div p { color: green; }</td>
   <td>0</td>
   <td>0</td>
   <td>0</td>
   <td>2</td>
   <td>Specifies style for two elements; therefore, number of elements box gets value of '2'.</td>
  </tr>
  <tr>
   <td>div #myParag { color: blue; } </td>
   <td>0</td>
   <td>1</td>
   <td>0</td>
   <td>1</td>
   <td>Not using style attribute, but uses an ID attribute. Uses no class. Impacts one element. Score = 101. Could have "won" over the next row by not specifying div element at all.</td>
  </tr>
  <tr>
   <td>div.big p { color: green; }</td>
   <td>0</td>
   <td>0</td>
   <td>1</td>
   <td>2</td>
   <td>No style attribute or ID attribute. Uses 1 class and 2 elements. Final score: 12. If in conflict with the previous row, the previous row would win and the paragraph would be blue and not green.</td>
  </tr>
 </tbody>
</table>

Precedence rules can be overridden with the switch `!important;` but this should be used with _extreme caution_ as it will create a "maintenance nightmare on a real-world project.
