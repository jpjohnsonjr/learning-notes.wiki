## About Ajax

Used to stand for "Asynchronous Javascript and XML". However, few apps use XML these days. Most now use plain text, plain HTML or JSON.

### Traditional Web App Flow

Web page --> Button is pressed, HTTP request sent --> Server

Server responds --> new page --> Web page

This happened even if returned page was 99% identical to original. Same page needed to be sent just to return a minor update. 

### Ajax Web App Flow

Web page --> HTTP Request sent by Javascript --> server

Server responds --> Small piece of data that's inserted into current page --> web page

