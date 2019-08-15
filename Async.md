Async

1: Two rules for defining an error first call back:
--the first argument is is reserved for an error object.
--the second argument of the callback is reserved for any successful response data.

2: The mismatch between sequential brain planning and callback-driven async code is only part of the problem with callbacks


3: Promises are just a simpler/cleaner/more efficient way to write a callback

4: Promises are intentionally designed to provide useful, repeatable answers to avoid some trust issues created by callbacks: 
--Call the callback to early
--Call the callback too late/never
--Call the callback too few or too many times
--Fail to pass along the correct environment/params
--Swallow any errors.