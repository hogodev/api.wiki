### 1. Sigup API
URL: http://avalanche.hogodoc.com/HoGo/api/v1/CreateUser
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
|ServiceID|string | Use fixed value is: hogo  |
|ServiceKey|string | Use fixed value is: hogo  |
|EmailAddress|	e-mail address|	(Required) user e-mail address|
|Password	|string of 6 or more characters	(Required) user password|
|FirstName|	|string	|(Required) user’s first name|
|MiddleName|	|string	(Optional) user’s middle name|
|LastName|	|string	(Required) user’s last name|
|Company|	string	(Optional) user’s company name|
|TimeZone	|Number |User time zone value (from mobile device); offset from UTC. Default value: -5|

### Response example
Success OK 
```json
{
  “status”:”OK”
}
```
ERROR
```json
{
  “status”:”UserAlreadyExist”, "status_desc":"There is a user who has same e-mail value"
}
```
```json
{
  “status”:”SessionIDNotFound”, "status_desc":""
}
```
```json
{
  “status”:”SessionExpired”, "status_desc":""
}
```
```json
{
  “status”:”InputParameterError”, "status_desc":""
}
```