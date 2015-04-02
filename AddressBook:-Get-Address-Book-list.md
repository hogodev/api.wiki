## Get Address Book list
### Post Param
URL: https://www.hogodoc.com/HoGo/api/v1/GetRecipientListDetail 

METHOD: POST

|Name|Data Format|Description|
|:----|:----|:----|
SessionID|String |Authen token response from Login step |
DisplayLength| Int |Number of record return (page size for paging, ex 20)|
DisplayStart|Int| Start index of record|
sEcho| Int | Page number |
SearchString| String| (Optional) The key search|

### JSON response
```json
{
"status":"OK",
"recipient_detail":[
{
"id":"e89f0a3b33d44edd860f8af3e6822d0d",
"first_name":"John",
"lastmodify_date":"Apr 12, 2014 10:11:14 PM",
"create_date":"Apr 12, 2014 10:11:14 PM",
"status":1,
"middle_name":"",
"be_user_id":"Hx93jf2ZyoMt7XbeZ37m2ZNaxmfo0ocd",
"company":"",
"e-mail":"john.de@gmail.com",
"last_name":"Deere"
},
{
"id":"e89f0a3b33d44edd860f8af3e6822d0d",
"first_name":"John",
"lastmodify_date":"Apr 12, 2014 10:11:14 PM",
"create_date":"Apr 12, 2014 10:11:14 PM",
"status":1,
"middle_name":"",
"be_user_id":"Hx93jf2ZyoMt7XbeZ37m2ZNaxmfo0ocd",
"company":"",
"e-mail":"john.de@gmail.com",
"last_name":"Deere"
}
],
"sEcho":0,
"totalResult":20
}
```

ERROR
```
{
  "status":"SessionIDNotFound", "status_desc":""
}
```
```
{
  "status":"SessionExpired", "status_desc":""
}
```
```
{
  "status":"InputParameterError", "status_desc":""
}
```