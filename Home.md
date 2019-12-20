# CONNECT AND EXPRESS IN DEPTH

Welcome in this repository about learning [Connect](https://www.npmjs.com/package/connect) and [Express](http://expressjs.com/) . I have built a simple Express application in the repository called article reader where I just touch a glimpse of what express is and how it can be used to craft a web application rapidly.

In this repository, we are dive in more deeply in Express and Connect world. These two popular Node modules are used by many web developers.

We will study the following:

- Understand what Connect and Express are for,
- Using and creating middleware,
- Creating and configuring an Express application,
- Using key Express techniques for error handling, views and forms rendering,
- Using Express architectural techniques for routes, REST API, and authentication.

We will start by creating a basic Connect application. Later we will see how to build more complex Express application by using express popular techniques.

## Connect

According to npm registry website [npmjs](https://www.npmjs.com/), [Connect](https://www.npmjs.com/package/connect) is :

> is an extensible HTTP server framework for node using "plugins" known as middleware.

We will see how its middleware can be used to build simple web applications and how ***middleware ordering*** matters. This will help us build more modular Express applications later.

### Setting up a Connect application

**Express** is build on top of **Connect**. But we can use Connect alone to build a fully functionally web app.
We download and install Connect from the npm registry by using the following command :

> `npm install connect@3.4.0`

We then then add a minimal "Hello World" Connect application to try it out.

```js
const app = require('connect')();
app.use((req, res, next) => {
   res.end('Hello World!');
});
app.listen(3000);
```

### Understanding how Connect middleware works

In Connect, a ***middleware component*** is a **JavaScript function** that by convention accepts three (3) arguments: a **request object**, a **response object**, and an argument commonly named ***next**.   
Next is a _callback function_ indicating that the component is done and the subsequent middleware component can be executed.

Before the middleware runs, Connect uses a **dispatcher** that takes in requests and hands them off to the first middleware component added to the application.

![Life cycle of two HTTP requests making their way through the Connect server](https://github.com/OpenTechConsult/connect_express_example/blob/master/assets/requests_lifecycle.png "Connect HTTP request life cycle")

The design of the middleware API means that more-complex behavior can be composed of smaller building blocks. In the next section we will see how to do this by combining components.

### Combining middleware

Connect provides a method call **`use`** for combining middleware components. We are going to define two middleware functions and add them both to the application. The first function is the simple "Hello World" function. The second function is a logger.

```js
const app = require('connect');
// Prints HTTP method and requests URL and calls next()
function logger(req, res, next) {
   console.log('%s %s', req.method, req.url);
   next();
}

// Ends response to HTTP request with "hello world"
function hello(req, res) {
   res.setHeader('Content-Type', 'text/plain');
   res.end('hello world');
}
connect().use(logger).use(hello).listen(3000);
```

This middleware has two functions with different signatures. One with the next method and the other without the the next method. The component without the end method is to signify that this component finishes the HTTP response and never needs to give control back to the dispatcher.

The use() function returns an instance of Connect application and it support method chaining. But the method chaining is not required. We can write something like this :

```js
const app = connect();
app.use(logger);
app.use(hello);
app.listen(3000);
```

Now we are going to look at **why**  the ordering of middleware **.use()** call is important, and how to strategically  use the ordering to alter the way our application works.

### Ordering Middleware

Ordering middleware can affect how our application behave. Execution can be stopped by omitting nex(). Middleware can be combined to implement features such as authentication.

Let consider the previous example where the logger component is used first followed by the hello component. In that example Connect logs to the stdout and then responds to HTTP request.

But what would happen if the order of which the components were used is switched?

```js
const connect = require('connect');
// Prints HTTP method and requests URL and calls next()
function logger(req, res, next) {
   console.log('%s %s', req.method, req.url);
   next();
}

// Ends response to HTTP request with "hello world"
function hello(req, res) {
   res.setHeader('Content-Type', 'text/plain');
   res.end('hello world');
}
connect().use(hello).use(logger).listen(3000);
````
In that case, the hello component is called first and respond to HTTP request as expected. But the logger is never called because hello never calls next(). The control is never passed back to the dispatcher to invoke the next middleware component. What we need to understand is that when a component doesn't call next() no remaining middleware in the chain will be invoked.

### Creating configurable middleware

Let's look at how to create configurable more generic and reusable middleware. Middleware follow a common pattern in order to provide configuration capabilities. That pattern is the use of **closure**. The structure of a simple  configurable middleware is as follow : 

```js
function setup(options) {
    // setup logic

    return function(req, res, next) {
          // middleware logic
    }
}
````

Here is how this middleware is used

> `app.use(setup({ some: 'options'}));`

We will apply this technique to build three reusable, configurable middleware components

* A logger component with a configurable printing format
* A router component that invokes functions based on the requested URL
* A URL rewriter component that converts URL slugs to IDs

To begin with we are going to expand on the logger component to make it more configurable. To achieve that we just need to pass additional arguments to the middleware to change its behavior. Using a configurable component in our application look like this:
```js
const app = connect()
                .use(logger(':method :url')) // logger accepts a string that describe the format it should print 
                .use(hello);
````

To **implement** the configurable logger component, we first need to define a **setup** function that accepts a single string argument (we call it format). When **setup** is invoked, a ***function is returned*** and it is the middleware component that Connect. 

The returned component retain access to the **format** variable  (thanks to closure) event  after the setup function has returned. The **logger** then replaces the _tokens_ in the format string with the associated request properties, log to stdout and then calls next(). 
The logger middleware component can now be .use() multiple time in a simple application with different configurations, or reuse this logger code in any number of _node-connect_ application.

To use the logger middleware, you need to pass it a string that includes some of the properties found on the request object.

> For example `.use(setup(':method :url'))` prints the HTTP method (GET, POST, and so forth) and URL of each request.



