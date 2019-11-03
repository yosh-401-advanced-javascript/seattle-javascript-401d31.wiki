
Redux store is made to hold state and keep it intact
Actions are the only way to change state is to emit an action, an object describing what happened
Reducers take in the  action, and returns a new state

Principles of Redux
Single source of truth: One application state object is managed by one store
Only way to change the state is to emit an action
To specify how state is transformed by actions, write pure reducers

Redux Thunk
Thunk is a middleware that lets you call action creators that return a function instead of an action object