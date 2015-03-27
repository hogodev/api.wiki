## Get Address Book list
### Post Param
URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetRecipientListDetail 

METHOD: POST
|Name|Data Format|Description|
|:----|:----|:----|
|SessionID|String |Authen token response from Login step |
|DisplayLength| Int |Number of record return (page size for paging, ex 20)|
|DisplayStart|Int| Start index of record|
|sEcho| Int | Page number |
|SearchString| String| (Optional) The key search|

Search AddressBook
```
  params.put("SessionID", SessionID);
  params.put("DisplayLength", 20);// Number of record return
  params.put("DisplayStart", 0); // Defult 0
  params.put("sEcho", 0); // Defult 0
  params.put("SearchString","any text to search");
```
### JSON response
```
{
"status":"OK",
"recipient_detail":[
{
"id":"e89f0a3b33d44edd860f8af3e6822d0d",
"first_name":"Vuong",
"lastmodify_date":"Apr 12, 2014 10:11:14 PM",
"create_date":"Apr 12, 2014 10:11:14 PM",
"status":1,
"middle_name":"Loan",
"be_user_id":"Hx93jf2ZyoMt7XbeZ37m2ZNaxmfo0oXO",
"company":"",
"e-mail":"kimloan2708@gmail.com",
"last_name":"Kim"
},
{
"id":"a8a19d042dd94fc096e93ef1ad6d2dc1",
"first_name":"Tran",
"lastmodify_date":"Mar 28, 2014 11:16:37 PM",
"create_date":"Mar 28, 2014 11:16:37 PM",
"status":1,
"middle_name":"Minh",
"be_user_id":"U2fEqVFbKNblWspAHo3Sraj1ulKyKOgL",
"company":"TMH",
"e-mail":"tmhao2005@gmail.com",
"last_name":"Hao"
},
{
"id":"03d98ecf53444315ad6fa1cd8b5904c0",
"first_name":"Tran",
"lastmodify_date":"Mar 27, 2014 8:45:06 PM",
"create_date":"Mar 27, 2014 8:45:06 PM",
"status":1,
"middle_name":" Minh",
"be_user_id":"WD1EiS3CWS1eO8ovYScXTqYBMirZplR6",
"company":" KG General Hospital",
"e-mail":"tmtrung2005@gmail.com",
"last_name":" Trung"
}
],
"sEcho":0,
"totalResult":20
}
```

ERROR
```
{
  “status”:”SessionIDNotFound”, "status_desc":""
}
```
```
{
  “status”:”SessionExpired”, "status_desc":""
}
```
```
{
  “status”:”InputParameterError”, "status_desc":""
}
```