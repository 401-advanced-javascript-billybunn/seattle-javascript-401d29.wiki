
## `router.param(name, callback)`
Using `router.param` is similar to `app.use`—which uses middleware for each http method. `router.param` triggers middleware only when a route with the parameter name is used. It's a way of making a piece of middleware run only for certain routes. 

## mongoose
Mongoose is a way to **model** data put into a mongo database. When the mongoose module is installed in a program, it can be used to add methods to a schema that allow us to interact with mongo. It saves us the trouble of writing a bunch of code/logic to read/write/edit/delete records in mongo. It uses middleware called _hooks_ to do this.


## Resources
### Read
* [express router.param() middleware](https://expressjs.com/en/4x/api.html#router.param)
* [mongoose middleware](https://mongoosejs.com/docs/middleware.html)
### Skim and Bookmark]()
* [mongoose subdocs](https://mongoosejs.com/docs/subdocs.html)
* [mongoose populate virtuals](https://mongoosejs.com/docs/populate.html#populate-virtuals)