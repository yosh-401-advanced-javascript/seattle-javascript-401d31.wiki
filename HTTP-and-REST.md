Status Code BreakDown

1xx: Informational Messages, ignored in HTTP/1.1

2xx: Successful
This tells the client that the information was successfully processed. The most common being 200 for OK for a get request.
202 - accepted -- the request was accepted but may not include all of the resources.
204 - no content -- no message in the body response
205 - reset content -- tells the client to reset its document view
206 - partial content -- response only contains partial content

3xx: Redirection
This requires the client to take additional action -- most commonly to jump to a different URL to fetch resources. 
301 - moved permanently -- it now lives at a different URL
303 - see other -- temporarily located at a new URL
304 - not modified -- server has determined that the resource has not changed and the client should used its cached copy

4xx: Client Error
Used for when the server thinks that the client is at fault.
400 - bad request -- the request was bad
401 - Unauthorized -- The request requires authentication
403 - forbidden -- the server has denied access tot he resource
404 - not found -- resource is invalid and doesn't exist on the server
405 - method not allowed -- invalid HTTP verb used in the request
409 - conflict -- server could not complete the request because the client is trying to modify a resource that is newer than the time stamp

5xx: Server Error
501 - not implemented -- the server doesn't yet support the requested functionality
503 - service unavailable -- happens if an internal system on the server has failed, or the server is overloaded.