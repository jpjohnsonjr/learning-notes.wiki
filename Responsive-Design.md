## About
Responsive design is meant to address the challenge that people browse website on different sites, and in fact, browsing on mobile devices has exceeded browsing on PCs for some time. Responsive site is "designed to adapt its layout to the viewing environment by using fluid, proportion-based grids, flexible images, and CSS3 media queries."

"Content is like water" - It should be the same but fills to the shape of the container. Content verbosity or its visual delivery may change. Some parts of the site may be hidden in the mobile site.

An alternative to a responsive design is a "server-side" technology. Issues with this approach: 

* High risk of feature diversion
* Mobile devices too varied in size among themselves; sacrifices user experience

Responsive design is a solution to these challenges.

### Layout

The most common layout in responsive design is a 12-column grid responsive layout. This is what Twitter bootstrap uses. Used because of the "factors of 12" -- can be subsidized into 1,2,3,4,6 -- anything that can add up to 12. 1/12 is about 8.33% of the screen. Leads to this handy calculation for percentage of screen:

* 1 col = 8.33%
* 2 col = 16.66%
* 3 col = 25%
* 4 col = 33.33%
* 5 col = 41.66%
* 6 col = 50%
* 7 col = 58.33%
* 8 col = 66.66%
* 9 col = 75%
* 10 col = 83.33%
* 11 col = 91.66%
* 12 col = 100%

Allows also nested layout.

### Considerations for mobile sites

Mobile sites will zoom out unless you tell them otherwise. Need this metatag: 

    <meta name="viewport" content="width=device-width, initial-scale=1">





