# Using Error Handling Middleware

All applications have errors. Errors can be at the **system level** or at the **user level**. We as developer, need to be prepare to handle errors situations. Connect implements an minimal ***error-handling variant of middleware that follows the same rules as regular middleware***. But this kind of middleware accepts an **error object** along with the request and response object. 

Connect's error handling is intentionally minimal, allowing the developer how errors should be handled. We can for instance just pass the **system or application errors** through the middleware. Or we can pass **user errors** (password invalid). Or we can pass a combination of both.

In this part, we are going to use both types, and we'll learn how error-handling middleware is worked. We are going to learn the following

* Using Connect's default error handling
* Handling application error ourselves
* Using multiple error-handling middleware components

## Using Connect's default error handler

Let's consider the following middleware component which will throw a **ReferenceError** error because the function foo() is not defined by the application.

```js
.use((req, res) =>{
   foo();
   res.setHeader('Content-Type','text/plain');
   res.end('End of the game');
})
.listen(3000);
````
When executing this portion of code, Connect will respond with a **_500 status code_**, a response body containing the **_Internal Server Error_** and more information about the error. This is OK but in a real application, we might want to send those error to **_logging deamon_**.
