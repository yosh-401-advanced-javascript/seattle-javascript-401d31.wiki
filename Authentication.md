Basic Authentication enforces access control to web resources because it does not require cookies session ids or login pages, instead it used basic fields in the HTTP header.

No confidentiality it provided by basic authentication. Basically, it's not secure. 

JWTs, on the other hand are a good way of securely transferring information between a client/server pair. 
JTW's are build out of a 
-header
--typically consists of the type of token and the signing algorithm
-payload
--this contains the claims which are statements about, typically the user.
-signature
--this is the encoded header and the encoded payload, a secret and the algorithm specified by the header