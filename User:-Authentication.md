### Login API
URL: https://www.hogodoc.com/HoGo/api/v1/Login

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
EmailAddress	|string	|(Required)|
Password	|string	|(Required) Password must be hash md5 before post request|
KeepMeLogin	|boolean	|(Optional) Keep user’s session long term, default: false


### Response example
Success OK 
```json
{
  "status":"OK",
  "token":"e10adc3949ba59abbe56e057f20f883e" 
}
```
ERROR
Wrong Password
```json
{ 
  "status":"WrongPassword", 
  "status_desc":"Password did not match"
}

```


Lack of request parameter
```json
{
  "status":"InputParameterError",
  "status_desc":"Required input parameters were not found"
}
```