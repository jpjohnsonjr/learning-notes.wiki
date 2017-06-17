## About
Most popular HTML, CSS, and JS framework for developing responsive, mobile-first projects. Developed by Twitter engineers. GitHub has 90k likes. Mostly contains CSS classes. JS framework based on JQuery framework; allows plug-ins. Called "mobile-first" because it deals with how to display on a mobile site first. 

Claim is that coding for mobile first is better strategically. Idea is to play for mobile first. From a coding standpoint, both are valid approaches. But "mobile first" does mean planning mobile from the start.

### Disadvantages

No. 1 complaint is that it is too big and too bloated. Contains a lot of features that will probably never be used. The claim is that you can write a customized one that it is targeted / smaller. Will take a lot longer and be more error-prone.

### Basics of Bootstrap

* Will come with three folders: css, fonts, js, and an `index.html` file. 
* Requires jQuery.
  * No real difference between jQuery 1.x and 2.x. Only real difference is that 2.x no longer supports IE v6, 7, or 8.

This convention will allow gradual customization of a bootstrap stylesheet:

    <link rel="stylesheet" href="css/bootstrap.min.css">
    <link rel="stylesheet" href="css/styles.css">

Having the custom stylesheet declared after will cause anything in the custom file to override what's in the bootstrap file, but use the bootstrap file as default. 

