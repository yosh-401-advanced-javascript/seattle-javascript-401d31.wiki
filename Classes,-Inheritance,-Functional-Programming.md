Some definitions to remember:

Delegation and Differential Inheritance:
delegate prototype is an object that serves a base for another object. New objects get a reference to the prototype. Accessing a property on the new object, checks its own properties first, then if no property is there, to starts running up the prototype chain. -- Method delegation is a good way to preserve memory resources because only one copy is needed and shared by all instances.

Factory Function:
Any function that creatures a new object that is not a constructor:
--Object.create(); as example. Property delegation can be avoided by setting the prototype to null => Object.create(null);

Concatenative Inheritance/Cloning and Mixins:
Process of copying the properties from one object to another would retaining a reference between the two.
Cloning is a good way to store default states for objects: Object.assign(); for example. (What is a mixin?)

Functional Inheritance:
Makes use of a factory function and adds new properties using concatenative inheritance.
Functions created to extend existing objects are functional mixins (there we go). This is great for encapsulating private data.