## Single sigup and authentication API
### Post Param
URL: http://avalanche.hogodoc.com/HoGo/api/v1/novatium/register

METHOD: POST

|Name|Data Format|Description|
|:----|:----|:----|
|ApiKey|string | Please contact HoGo to register ApiKey|
|EmailAddress|	e-mail address|	(Required) user e-mail address|
|Password	string |of 6 or more characters	(Required) user password, Hash  MD5|
|FirstName|	string	|(Required) user’s first name|
|LastName|	string	|(Required) user’s last name|
|Company|	string	|(Optional) user’s company name|

### Response example
#### Success OK status
```json
{
  "status":"OK",
  "token":"e10adc3949ba59abbe56e057f20f883e" 
}
```
#### ERROR Status
Invalid ApiKey
```json
{
  "status":"InputParameterError", 
  "status_desc":"Invalid Service"
}
```

Password < 6 characters
```json
{
  "status":"InputParameterError",
  "status_desc":"Password is too short; less than 6 characters"
}
```

Lack of request parameter
```json
{
  "status":"InputParameterError",
  "status_desc":"Required input parameters were not found"
}
```

First name contains speacial character
```json
{
  "status":"InputParameterError", 
  "status_desc":"FirstName/LastName contains speical characters"
}
```