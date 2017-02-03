Seneye Local Data Exchange transfer information using Javascript Object Signing and Encryption protocol. 

# What is the JOSE structure?

JOSE consist of three parts separated by dots (.), which are:

    Header
    Payload
    Signature

Therefore, a JWT typically looks like the following.

xxxxx.yyyyy.zzzzz


## Header

The header typically consists of two parts: the type of the token, which is JWT, and the hashing algorithm being used, such as HMAC SHA256.

For example:
```json
{
  "alg": "HS256"
}
```
Then, this JSON is Base64Url encoded to form the first part of the JOSE.

## Payload

Information relating to the SUD is contained in the payload.
The payload is then Base64Url encoded to form the second part of the JOSE.

```json
{  
   "ver":"1.0.0",
   "SUD":{  
      "id":"F5001E4050F9D1B6AE0B84A60D002004",
      "name":"SUD Device",
      "type":3,
      "TS":1486116880,
      "data":{  
         "S":{  
            "W":1,
            "T":0,
            "P":0,
            "N":0,
            "S":0,
            "K":0
         },
         "T":26.125,
         "P":8.66,
         "N":0.010,
         "K":0,
         "L":0,
         "A":0
      }
   }
}
```
### Payload JSON description

#### "Ver"
* SUD firmware version

#### "SUD" : Contains SUD information and data

|  Key    |   Description  | 
|---------|:---------------|
|   id    | SUD serial number        | 
|   name  | SUD name     | 
|   type  | SUD type [1 : Home] [2 : Pond] [3 : Reef ]           | 
|   TS    | Time of reading as Unix time-stamp          | 
|   data  | SUD data         | 

#### "data" : Contains SUD status flags and experiment readings

|  Key    |   Description  | Data Type
|---------|:---------------|:---------
|   S     | SUD Status        |   JSON object
|   T     | Temperature     | Float
|   P     | pH - missing if slide error    | Float 
|   N     | NH3 - missing if slide error   | Float
|   K     | Kelvin   - Reef only        | Integer
|   L     | Lux       - Reef only | Integer
|   A     | PAR       - Reef only  | Integer

##### Kelvin
* Actual numeric value of the colour temperature in Kelvin. 0 indicates the value is "Not a Kelvin" and the Kelvin status flag will be 1.
If the value is not a valid Kelvin then the color of the light does not fit to the Kelvin line 
on the [CIE colourspace](http://answers.seneye.com/en/Seneye_Products/seneye_USB_device/seneye_reef_light_meter_functions/no_kelvin_on_light_readings)

#### "S" : SUD status flags
|  Key    |   Description  | Value: 0       | Value: 1      |
|---------|:---------------|:---------------|:--------------|
|   W     | Water          | Out of water       | In water
|   T     | Temperature    | Within limits  | Outside limits
|   P     | pH             | Within limits  | Outside limits
|   N     | NH3            | Within limits  | Outside limits
|   S     | Slide          | Slide OK       | Slide expired / not fitted
|   K     | Kelvin         | Is a Kelvin    | Not a kelvin

## Signature

To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

The signature will be created in the following way:

HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret)

The signature is used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn't changed along the way. 