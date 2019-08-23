Mongoose

- Mongoose has 4 types of middleware - Document, model, aggregate and query.
- In document middleware 'this' refers to the document, with query middleware 'this' refers to the query, in aggregate middleware 'this' refers to the aggregation object and in model middleware 'this' refers to the model.
-Aggregate middleware is for MyModel.aggregate() -- this executes when ypu call exec() on an aggregate object
-Pre middleware functions are executed one after another, when 'next' is called
-Middleware are useful for atomizing model logic. Here are some other ideas:
   complex validation
   removing dependent documents (removing a user removes all his blogposts)
   asynchronous defaults
   asynchronous tasks that a certain action triggers