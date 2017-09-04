## How to get the data

All of the data are stored as JSON data at http://davids-restaurant.herokuapp.com/categories.json . This is a Ruby on Rails app. 

The fact that the data is located on a different URL is a bit of a problem due to the "same source" or "same origin" rule. What that means is that if you load JavaScript that tries to reach out through ajax, the browser will stop activity and not allow it because it's running as you. If JavaScript was allowed to reach out to other domain names that it shouldn't be able to access. 

So how can we get the data? That's where a technology called Cross Origin Resource Sharing (CORS) comes in. CORS has some HTTP headers that let the browser know that it is safe. 

**Tip:** Looking at JSON data in Chrome developer tools will structure it in a more readable way. 

## Examples

In the example of the restaurant page, two HTML snippets have been created. The first is just a heading for the menu categories page:

    <h2 id="menu-categories-title" class="text-center">Menu Categories</h2>
    <div class="text-center">
      ...
    </div>

The second provides a template for the menu categories:

    <div class="col-md-3 col-sm-4 col-xs-6 col-xxs-12">
      <a href="#" onclick="$dc.loadMenuItems('{{short_name}}');">
        <div class="category-title"> 
          <img width="200" height="200" src="images/
          menu/{{short_name}}/{{short_name}}.jpg" alt="{{name}}">
          <span>{{name}}</span>
        </div>
      </a>
    </div>

As we get an array of these categories, will loop over the snippet, make a copy of it, and insert HTML and keep building the HTML.

The double-curly braces (`{{...}}`) known as "mustaches", have the properties that are to be inserted in the HTML. Every time the loop passes over the array, the "short name" property names will be substituted for the "short name" of the menu item.

## Javascript role

The `script.js` file declares variables for a series of URLs. For example, take the following code:

    var homeHtml = "snippets/home-snippet.html";
    var allCategoriesUrl = 
       "http://davids-restaurant.herokuapp.com/categories.json"; // [1]
    var categoriesTitleHtml = "snippets/categories-title-snippet.html"; [2]
    var categoryHtml = "snippets/category-snippet.html";

What's going on in this code?

1. Returns all of the categories that we have in our menu as adjacent string 
2. Passes snippets of code

The `script.js` also includes this section that returns the values that will fill the menu categories. Here's what it looks like:

    var insertProperty = function (string, propName, propValue) { 
      var propToReplace = "{{" + propName + "}}";
      string = string 
        .replace(new RegExp(propToReplace, "g"), propValue);
      return string;
    }

This is the function that takes values from the JSON file and replaces them in the code snippet of different menu categories.

Here's the function that loads the menu categories view:

    dc.loadMenuCategories = function () { 
      showLoading("#main-content");
      $ajaxUtils.sendGetRequest( 
        allCategoriesUrl, 
        buildAndShowCategoriesHTML);
    }

This is the section that actually builds HTML for the categories based on the data from the server

    function buildAndShowCategoriesHTML (categories) { 
      $ajaxUtils.sendGetRequest( 
        categoriesTitleHtml, // [1]
        function (categoriesTitleHtml) { 
          $ajaxUtils.sendGetRequest( // [2] 
            categoryHtml,
            function (categoryHtml) { // [3]
              var categoriesViewHtml = 
                buildCategoriesViewHtml(categories, categoriesTitleHtml, CategoryHtml);
              insertHtml("#main-content", categoriesViewHtml); // [4]
             },
             false);

What's going on in this code? 

1. Requests the `categoriesTitleHtml` file. Recall that this was declared as a variable earlier that stores the URL.
2. Issues a second Ajax request after getting the results of the first one
3. The request is for the `categoryHtml` snippet. This, too, was declared earlier as a variable that stores that URL. 
4. Inserts the content in the HTML in the element that has ID "main-content".

What does the `buildCategoriesViewHtml` function look like?

    function buildCategoriesViewHtml(categories, categoriesTitleHtml, categoryHtml) { 

      var finalHtml = categoriesTitleHtml;
      finalHtml += "<section class='row'>";

      //Loop over categories 
      for (var i = 0; i < categories.length; i++) { 
        // Insert category values 
        var html = categoryHtml;
        var name = "" + categories[i].name; 
        var short_name = categories[i].short_name;
        html = insertProperty(html, "name", name); 
        html = insertProperty(html,"short_name",short_name);
      finalHtml += html;
    } 


