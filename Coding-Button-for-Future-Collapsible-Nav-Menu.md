## About
Twitter Bootstrap includes a code for a collapsible menu:

    <div class="navbar-header">
      <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" 
       data-target="#bs-example-navbar-collapse-1" aria-expanded="false">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      <a class="navbar-brand" href="#">Brand</a>
    </div>

### Explanation

Here's a breakdown of some of the elements above. 

* The class `navbar-toggle` controls the positioning of the whole button. It includes an `@media` query that causes it to only display below a certain screen size. 
* The `collapsed` class is not actually in the Bootstrap CSS. It indicates to a plug-in that it will go away when selected.
* The `data-` attributes are HTML API attributes that allow JavaScript plugins or JavaScript code in general to get at these attributes in a standardized way. 
* The `aria-expanded="false"` attribute is for screen readers.
* The `<span class="sr-only">Toggle navigation</span>` element and content indicates that this content will only be visible to screen readers. It will not show up on the screen.
* The `"#colapsable-nav"` ID refers to an ID made up by the developer to indicate a section that will populate the collapsible navigation.





