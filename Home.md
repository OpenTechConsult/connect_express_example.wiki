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
