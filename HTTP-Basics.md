## About

HTTP is the language, or protocol, in which the client (browser) communicates with the browser. HTTP = HyperText Transfer Protocol. It's based on a request / response _stateless_ protocol. It is "stateless" because each response does not depend on any previous requests that the browser made. Server in fact has no record that the client or browser has requested anything from it before. 

## How does it work?

* The client (usually the browser) opens the connection to the server
* Client sends HTTP request for a particular resource
* Server sends HTTP response to the client (w/ resource)
* Client closes connection to the server

## Identifying resources on the web

* URN: Uniform Resource Name - Uniquely identifies resource or name of resource. Does not tell us how to get the resource. 
* URI: Uniform Resource Identifier -- Uniquely identifies resource or location of resources. Does not necessarily tell us how to get the resource; context is usually missing. 
* URL: Uniform Resource Locator -- form of a URI that provides the information on how to get the resource. Starts with http://

## HTTP Request Structure (GET)

Example: `GET /index.html?firstName=Yaakov HTTP/1.1`

* Starts with `GET` which is almost like a command. Command is called a method. 
* Followed by URI string, in this case `index.html`
* Then Query String`, in this case `?firstName=Yaakov`. Query string is not a requirement
* Finally `HTTP/1.1` is the version of the language.

This command is only issued once the browser already connected to the server, which is why the address looks like a URI and not a URL.

### Examples of HTTP Methods

A brief list of HTTP methods:

Method Name   | What it Does
---   | ---
Get   | Retrieves the resources; Data is passed to server as part of the URI
Post  | Sends data to server in order to be processed; Data is sent in the message body

## HTTP Response Structure

Example:

`HTTP/1.1  200  OK`

First part is HTTP version. Second is response status code. Third is English phrase describing the status code. 

### Common Response Status Codes

* 200 - OK
* 404 - Not Found
* 403 - Forbidden
* 500 - Internal Server Error



