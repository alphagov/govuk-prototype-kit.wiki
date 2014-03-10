# Getting started

Before anything else there are a few things it's important to know.

## Technology

This application is written in [NodeJS](http://nodejs.org/) in the [ExpressJS](http://expressjs.com/) framework. It also contains some additional code written in plain Node. 

While you don't need to know either to create a prototype it's worth noting any code needs to be valid JavaScript. If you do write your own code you should also look to the documentation for Node and Express for guidance.

## How to work

When building a prototype you'll be doing the following:

1. creating a URL for each page in your prototype
1. creating routes for each URLs
2. creating templates to render a HTML page for each route
3. creating CSS to style those pages

### Creating URLs

Decide the pages you want in your prototype and decide the URL that should be used for each.

### Creating routes

Routes link a URL pattern to the code that produces the page.

Every URL on your prototype is made this way: **site name** + **route**. For example, with a route of `/sample` the URL is:

    http://localhost:3000/sample
    
All routes for the application are defined in the [routes.js](https://github.com/tombye/express_prototype/blob/master/routes.js) file. They follow this format:

    verb(route, callback(request, response) {
        response.render(template, data);
    });

Let's break this down into bits:

* **verb** : the type of request ('get' or 'post')
* **route** : the route section of the URL as explained above
* **callback** : a function that contains the code executed when that route is requested
* **request** : the 1st parameter sent to the callback, an object representing the HTTP request made
* **response** : the 2nd parameter sent to the callback, an object representing the HTTP response that will be sent
* **response.render** : method of the response object used to create a page to send back to the browser that made the request
* **template** : the 1st parameter sent to response.render, the name of the template file used to render the page, minus its `.html` extension
* **data** : the 2nd parameter sent to response.render, an object containing variables to send into the template

So as an example, a request for the URL `http://localhost:3000/sample` has this route:

    get('/sample', function(req, res) {
        res.render('sample', { 'assetPath' : '/public/' });
    });
    
We are declaring that for a `get` request for the `/sample` route we should run the code:

    res.render('sample', { 'assetPath' : '/public/' });
    
This is the `render` method of the `res` parameter being run with the parameters:

1. the template called `sample`
2. the `{ 'assetPath' : '/public/' }` data object.

Template files are found this way: `/views` + `template` parameter + `.html`. The `sample` template therefore points to the `/views/sample.html` file. 

In the same way, the template `/examples/template-partial-areas` would point to the `/examples/template-partial-areas.html` file.

### Creating pages

All HTML used in your prototype is stored in the [/views](https://github.com/tombye/express_prototype/tree/master/views) folder. Pages created outside of /views won't be recognised by the application.

Pages should have the `.html` extension and any non-HTML code in them should comply with the [Mustache](http://mustache.github.io/mustache.5.html) language specification.

Creating pages is covered properly [its own page]().
