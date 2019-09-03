Some info on event driven applications:

-All objects that emit events are members of the EventEmitter class, which is built into node.

-When events are emitted they are called synchronously.

-By default all listeners attached to an event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.

-its possible to call emitted events async by using the setImmediate() or process.nextTick() methods.