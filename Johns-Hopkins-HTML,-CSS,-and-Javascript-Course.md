<a name="start"></a>
# HTML, CSS, and Javascript Course Notes
Notes from Coursera Johns Hopkins Course

## Contents
* [Recommended Books](#books)
* [Week 1](#Week1)
  * [Resources](#resources)
  * [Module 1: Introduction to HTML5](#html5)
* [Week 2](#Week2)
  * [Module 2: Intro to CSS3](#css3)
    * [CSS Basics](#cssbasics)
    * [CSS Rules Conflict Resolution and Text Styling](#conflicts)
    * [The Box Model and Layout](#boxmodel)
    * [Introduction to Responsive Design](#responsive)
    * [Introduction to Twitter Bootstrap](#twitter)
   * [Module 2 Assignment](#mod2assignment) 
* [Week 3](#Week3)
   * [Module 3: Coding the Static Restaurant Site](#restaurantsite)
     * [Visit with the Client and Setup Overview](#clientvisit)
     * [Coding the Navigation Bar of the Site](#navbar)
     * [Coding the Homepage and the Footer](#homefooter)
     * [Coding the Restaurant Menu Pages](#menupages) 
   * [Module 3 Assignment](#mod3assignment)
* [Week 4](#Week4)
   * [Module 4: Introduction to Javascript](#introjavascript)
     * [Javascript Basics](#jsbasics)
     * [Javascript Types and Common Language Constructs](#jsconstructs)
     * [Objects and Functions in Javascript](#jsobjects)
     * [Arrays, Closures, and Namespaces](#arraysetc)
   * [Module 4 Assignment](#mod4assignment)
* [Week 5](#Week5)
   * [Module 5: Using Javascript to Build Web Applications](#webapps)
     * [Document Object Model Manipulation](#dom)
     * [Introduction to Ajax](#ajax)
     * [Using Ajax to Connect Restaurant Site with Real Data](#ajaxdata)

<a name="books"></a>
## [Recommended Books](https://www.coursera.org/learn/html-css-javascript-for-web-developers/supplement/yZexY/recommended-books)
See especially:
* [Web Design with HTML, CSS, JavaScript and jQuery Set](https://www.amazon.com/Web-Design-HTML-JavaScript-jQuery/dp/****1118907442) by Jon Duckett (Instructor's top pick)
* [HTML and CSS: Design and Build Websites](https://www.amazon.com/HTML-CSS-Design-Build-Websites/dp/1118008189) by John Duckett (Instructor's top pick for HTML / CSS)
* [JavaScript and JQuery: Interactive Front-End Web Development](https://www.amazon.com/JavaScript-JQuery-Interactive-Front-End-Development/dp/1118531647) by John Duckett (Instructor's top pick for Javascript)

[Back to top](#start)

<a name="Week1"></a>
## Week 1
Started May 31, 2017

<a name="resources"></a>
### Resources
* [Course FAQs](https://github.com/jhu-ep-coursera/fullstack-course4/blob/master/FAQ.md)

<a name="html5"></a>
### Module 1: Introduction to HTML5
#### Development Environment Set-up
* **Tools:** Get GitHub account, Google Chrome, Sublime Text 3 code editor, Git, BrowserSync, and NodeJS
* **MacOS Set-up:** Prepare Mac with tools
* [[GitHub and BrowserSync]]
* **Resources for Asking Questions:** [stackoverflow.com](http://stackoverflow.com), [jsfiddle.net](https://jsfiddle.net), [codepen.io](http://codepen.io), css-tricks.com(http://css-tricks.com)

[Back to top](#start)

#### HTML Basics
* **Lecture 1: What is HTML?** Includes a discussion of [[Technologies That Drive the Web]]
* **Lecture 2: Relevant History of HTML:** Includes a discussion of [[web standards organizations|Web Standards Organizations]]
* **Lecture 3: Anatomy of an HTML Tag:** Includes a discussion of tags that have no closing, attributes, spacing rules in tags, self-closing tags
* **Lecture 4: [[Basic HTML Document Structure]]**
* **Lecture 5: [[HTML Content Models]]**

[Back to top](#start)

#### Essential HTML5 Tags: Lectures 6 to 10
* **Lecture 6: Heading Elements (and some new HTML5 semantic comments):** Includes discussion of [[Semantic HTML Elements]]
* **Lecture 7: Lists** 
* **Lecture 8: HTML Character Entity References:** Discussion of how to [["escape" characters|Characters to Escape]] that are usually used in the syntax of HTML.
* **Lecture 9: Creating Links:** Internal links, titles for links, linking `<div>` tags, idea that an `<a>` tag is both a flow element and a phrasing element
* **Lecture 10: Displaying Images:** Using `<height>` and `<width>` attributes, accessing Chrome Developer Tools (`option-command-i` on a mac)

[Back to top](#start)

<a name="Week2"></a>
## Week 2
Started June 8, 2017

<a name="css3"></a>
### Module 2: Introduction to CSS3

<a name="cssbasics"></a>
#### Cascading Style Sheets Basics
* **Lecture 11: Power of CSS:** "Structure alone is not enough; see [CSS Zen Garden: The Beauty of CSS Design](www.csszengarden.com)
* **Lecture 12: [[Anatomy of a CSS Rule]]** 
* **Lecture 13: [[Element, Class, and ID Selectors]]**
* **Lecture 14: [[Combining Selectors]]**
* **Lecture 15: [[Pseudo-Class Selectors]]**

[Back to top](#start)

<a name="conflicts"></a>
#### CSS Rules Conflict Resolution and Text Styling
* **Lecture 16: [[Style Placement]]**
* **Lecture 17: [[Conflict Resolution]]**
* **Lecture 18: [[Styling Text]]**

<a name="boxmodel"></a>
#### The Box Model and Layout
* **Lecture 19: [[The Box Model]]**
* **Lecture 20: [[The Background Property]]**
* **Lecture 21: [[Positioning Elements by Floating]]**
* **Lecture 22: [[Relative and Absolute Element Positioning]]**

[Back to top](#start)

<a name="responsive"></a>
#### Introduction to Responsive Design
* **Lecture 23: [[Media Queries]]**
* **Lecture 24: [[Responsive Design]]**

[Back to top](#start)

<a name="twitter"></a>
#### Introduction to Twitter Bootstrap
* **Lecture 25: [[Introduction to Twitter Bootstrap]]**
* **Lecture 26: [[The Bootstrap Grid System]]**

[Back to top](#start)

<a name="mod2assignment"></a>
#### Module 2 Peer-graded Assignment
* [Instructions and Review Criteria](https://www.coursera.org/learn/html-css-javascript-for-web-developers/peer/1nPGO/module-2-coding-assignment)
* [Assignment Specs](https://github.com/jhu-ep-coursera/fullstack-course4/blob/master/assignments/assignment2/Assignment-2.md)
   * [[Notes on assignment specs]]

[Back to top](#start)

<a name="Week3"></a>
## Week 3
Started June 18, 2017

<a name="restaurantsite"></a>
### Module 3: Coding the Static Restaurant Site

<a name="clientvisit"></a>
#### Visit with the Client & Setup Overview
* **Lecture 27: [[Visit with the Client]]**
* **Lecture 28: [[Design Overview]]**
* **Lecture 29: [[Some Ground Rules and Overview of Setup]]**

<a name="navbar"></a>
#### Coding the Navigation Bar of the Site
* **Lecture 30: [[Coding Basics of Navbar Header]]**
* **Lecture 31: [[Coding Button for Future Collapsible Nav Menu]]**
* **Lecture 32: [[Coding Nav Menu Buttons]]**
* **Lecture 33: [[Fixing Navbar Layout, Text, and Dropdown Menus]]**

<a name="homefooter"></a>
#### Coding the Homepage and the Footer
* **Lecture 34: [[Coding the Jumbotron]]**
* **Lecture 35: [[Coding Navigation Tiles]]**
* **Lecture 36: [[Coding the Footer]]**

<a name="menupages"></a>
#### Coding the Restaurant Menu Pages
* **Lecture 37: [[Coding the Menu Categories Page]]**
* **Lecture 38: [[Coding the Single Menu Category Page]]**
* **Lecture 39: [[Testing Mobile Version on a Real Phone]]**

<a name="mod3assignment"></a>
#### Module 3 Assignment

* [Instructions and Review Criteria](https://www.coursera.org/learn/html-css-javascript-for-web-developers/peer/8VMXa/module-3-coding-assignment)
* [Assignment Specs](https://github.com/jhu-ep-coursera/fullstack-course4/blob/master/assignments/assignment3/Assignment-3.md)
  * [[Notes on Module 3 Assignment Specs]]

[Back to top](#start)

<a name="Week4"></a>
## Week 4
Started June 29, 2017

<a name="introjavascript"></a>
### Module 4: Introduction to Javascript

<a name="jsbasics"></a>
#### Javascript Basics

* **Lecture 40, Part 1: [[Adjusting Development Environment for Javascript Development]]**
* **Lecture 40, Part 2: [[Where to Place Javascript]]**
* **Lecture 41: [[Defining Variables, Function, and Scope]]**

<a name="jsconstructs"></a>
#### Javascript Types and Common Language Constructs
* **Lecture 42: [[Javascript Types]]**
* **Lecture 43: [[Common Language Constructs]]**
* **Lecture 44: [[Handling Default Values]]**

<a name="jsobjects"></a>
#### Objects and Functions in Javascript
* **Lecture 45: [[Creating Objects]]** - Includes parts both for creating objects using 'new Object()' syntax and using Literal syntax
* **Lecture 46: [[Functions Explained]]**
* **Lecture 47: [[Passing Variables by Value vs. by Reference]]**
* **Lecture 48: [[Function Constructors, prototype, and the 'this' Keyword]]**
* **Lecture 49: Object Literals and the 'this' Keyword:** See Lecture 49 video and JS sample file and pay special attention to discussion of 'this' keyword. 

<a name="arraysetc"></a>
#### Arrays, Closures, and Namespaces
* **Lecture 50: [[Arrays]]**
* **Lecture 51: [[Closures]]**
* **Lecture 52: [[Fake Namespaces]]**

<a name="mod4assignment"></a>
### Module 4 Assignment

* [Assignment Description](https://github.com/jhu-ep-coursera/fullstack-course4/blob/master/assignments/assignment4/Assignment-4.md)
* [[Annotated Assignment 4 Notes]]

<a name="Week5"></a>
## Week 5
Started August 8, 2017

<a name="webapps"></a>
### Module 5 Using Javascript to Build Web Applications

<a name="dom"></a>
#### Document Object Model Manipulation
* **Lecture 53: [[DOM Manipulation]]**
* **Lecture 54: [[Handling Events]]**
* **Lecture 55: [[The 'event' Argument]]**

<a name="ajax"></a>
#### Introduction to Ajax
* **Lecture 56: [[HTTP Basics]]**
* **Lecture 57: [[Ajax Basics]]**
* **Lecture 58: [[Processing JSON]]**

<a name="ajaxdata"></a>
#### Using Ajax to Connect Restaurant Site with Real Data
* **Lecture 59: [[Fixing Mobile Nav Menu Automatic Collapse]]**
* **Lecture 60: [[Dynamically Loading Home View Content]]**
* **Lecture 61: [[Dynamically Loading Menu Categories View]]**
* **Lecture 62: [[Dynamically Loading Single Category View]]**
* **Lecture 63: [[Changing 'active' Button Style Through Javascript]]**