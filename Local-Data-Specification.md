Seneye Local Data Exchange transfer information using Javascript Object Signing and Encryption protocol. 

#What is the JOSE structure?

JOSE consist of three parts separated by dots (.), which are:

    Header
    Payload
    Signature

Therefore, a JWT typically looks like the following.

xxxxx.yyyyy.zzzzz


##Header

The header typically consists of two parts: the type of the token, which is JWT, and the hashing algorithm being used, such as HMAC SHA256.

For example:
```json
{
  "alg": "HS256"
}
```
Then, this JSON is Base64Url encoded to form the first part of the JOSE.

##Payload

```json
 
```
 

The payload is then Base64Url encoded to form the second part of the JOSE.

##Signature

To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

The signature will be created in the following way:

HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)

The signature is used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn't changed along the way. 