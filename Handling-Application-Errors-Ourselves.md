# Handling Application Errors Ourselves

Connect offers a way to handle application errors ourselves. This is done by using **error-handling middleware**. For example, in development we might want to _respond to the client with a JSON representation_ of the error for quick and easy reporting, whereas in production respond with a simple _Server Error_ so as not to expose sensitive information.

Error-handling middleware function must be define to accept four (4) arguments - err, req, res, next - But regular middleware takes three (3) arguments.

Here is a code listing of an error middleware :

```js
const env = process.env.NODE_ENV || 'development';

// Error-handling middleware uses four arguments
function errorHandler(err, req, res, next) {
    
    res.statusCode = 500;
    switch (env) {
        case 'development':
            console.error('Error:');
            console.error(err);
            res.setHeader('Content-Type', 'application/json');
            res.end(JSON.stringify(err));
            break;
    
        default:
            res.end('Server error');
            break;
    }
}
module.exports = errorHandler;
````
> Use NODE_ENV to set the application's mode
> A common Connect convention is to use the NODE_END environnement variable (**process.env.NODE_END**)

When Connect encounters an error, it'll switch to invoking only error-handling middleware as shown in the following illustration.

![The lifecycle of an HTTP request causing an error in the connect server](https://dpzbhybb2pdcj.cloudfront.net/cantelon2/Figures/06fig03_alt.jpg)

Let's imagine that we have and application that allows people to authenticate to the administration area for a blog
If the routing middleware component for the user causes an error, both the blog and admin middleware are skipped (because they don't act as error handling middleware. Connect will then see that errorHandler accepts the error argument and will invoke it. Here is how the middleware component should look like :

```js
connect()
.use(router(require('./routes/user')))
.use(router(require('./routes/blog')))
.use(router(require('./routes/admin')))
.use(errorHandler);
```