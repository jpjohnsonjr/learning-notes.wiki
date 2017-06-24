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

For larger images, will use a background image. Method, for example, for large devices:

    @media (min-width: 1200px) {
      .jumbotron {
        background: url('../images/jumbotron_1200.jpg') no-repeat;
        height: 675 px;
        box-shadow: 0 0 50px #3F0C1F
        border: 2px solid #3F0C1F
        }
      }








