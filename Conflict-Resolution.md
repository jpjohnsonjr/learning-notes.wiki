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
<th>Style="..."</th>
<th>ID</th>
<th>Class, pseudo-class, attribute</th>
<th>No. of elements</th>
</tr>
</thead>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

For example ...

    <h2 style="color: green;">

Gets this score ...

<thead>
<tr>
<th>Style="..."</th>
<th>ID</th>
<th>Class, pseudo-class, attribute</th>
<th>No. of elements</th>
</tr>
</thead>
<tr>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
</table>
