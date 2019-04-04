### Definitions recap
* **encoding**: Transforming data into another format using a a _publicly available scheme_ so that some computer can properly read the data. Think of encoding plain text into binary data, base64, ascii, url encoding, unicode, etc. Encoded data can be decoded by anyone.
* **encryption**: Transforming data to keep it secret from others by using a secret key. If you have the encryption algorithm and the key, you can reverse the encryption and see the data in plain text.
* **hashing**: Transforming data into another fixed-length string. The same input always produces the same output. Hashing cannot be undone. Think of hashing passwords before you store them in a database so there's never any plain text stored; whenever a user logs in, their input is hashed the same way and matched with the hashed password in the database.

### Basic Authorization
So far we've learned that **Basic** authentication involves sending user credentials (ID and password) over the network in a post request. Usually these credentials are just base64 encoded, but that still leaves them vulnerable—_encoding_ transforms the data in a way that can be reversed by anyone.

So with Basic, we send `username:password` base64 encoded in the HTTP Authorization header. 
> `Authorization: Basic a;ldkjqpo9u44lkjalk`

### Bearer Authorization
Bearer authorization also uses data sent in the Authorization header, but this time uses a **token** instead of encoded ID/password info. 
> `Authorization: Bearer ds;alkfja;dlkmjka`

A **token** is 


---
###
* [RESTful Authentication Basics](https://blog.restcase.com/restful-api-authentication-basics/)
* [Encoding vs. Encryption vs. Hashing vs. Obfuscation](https://danielmiessler.com/study/encoding-encryption-hashing-obfuscation/)
* [The Web API Authentication guide, Bearer tokens](https://www.securitydrops.com/bearer-tokens/)
### Read
* [intro to jwt](https://jwt.io/introduction/)
* [are jwts secure?](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)
### Bookmark
* [jsonwebtoken docs](https://www.npmjs.com/package/jsonwebtoken)