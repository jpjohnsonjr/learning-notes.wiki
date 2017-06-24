## About

The "Jumbotron" is the large, featured image in the front. 

With planning to use Twitter Bootstrap framework, start by creating a div of container class:

    <div id="main-content" class="container">

Images folder contains several different versions of it, sized differently:, i.e. `jumbotron_1200.jpg`, `jumbotron_992.jpg`, `jumbotron_768.jpg`.

Bootstrap contains also class `jumbotron`, i.e.:

    <div class="jumbotron"> 

Loads image responsively. But can't stretch and contract the image when it is sized that way, which is a challenge when the image is small. The solution in Bootstrap is something like this:

    <img src="images/jumbotron_768.jpg" alt="Picture of restaurant" 
     class="img-responsive visible-xs">

Meaning:

* Use the 768px jumbotron jpg image
* Assign alt text "Picture of restaurant"
* Assign class `img-resopnsive` which is designed to scale the image at small sizes, but only do so when the screen size is extra small, via class `visible-xs`.




