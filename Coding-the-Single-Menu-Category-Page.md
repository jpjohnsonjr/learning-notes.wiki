## About

New in this section:

* Also possible to split an individual cell up into 12.
* Start off a grid by placing it in `<section class="row">`
* Bootstrap class `img-responsive` lets an image stretch out or contract depending on width of screen

## What to do when the content is beyond your control

Example situation: When the description gets a lot longer than expected, or when different elements are of different length.

* Can restrict number of characters
* Can hide text longer than a certain length
* Fix entire layout problem

Bootstrap has a special clear fix for a grid system: "Responsive column resets" -- class `clearfix`:

    <div class="clearfix visible-md-block visible-lg-block"></div>

