## HoGo REST API

### APIs List

* [Signup API](https://github.com/hogodev/api/wiki/Signup-API)
* [CreatePackage API](https://github.com/hogodev/api/wiki/Create-Package-API)
* [HistoryAPI](https://github.com/hogodev/api/wiki/History-APIs)

### Following is the design philosophy applied to HoGo API.
* API protocol must be HTTP or HTTPS
* API request parameters must be passed using query string for APIs that require GET
* API request parameters must be “application/x-www-form-urlencoded” for APIs that require POST
* API response body format must be JSON except when binary data returned
* All API response object has following properties


### General error status

|Status|Description|
|:----|:----|
|UserAlreadyExist|There is a user who has same e-mail value|
|SessionIDNotFound|Not found user Session ID or Session ID request not valid|
|SessionExpired|Session was expired|
|InputParameterError|Parameter request is not valid|
