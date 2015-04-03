### Get Document Detail API
URL: https://www.hogodoc.com/HoGo/api/v1/GetDocumentDetail

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
|DocumentID|	string	|(Required) Document ids separated by ‘,’|
|SessionID	|string|The Token authentication return by Login API|


### Response example
Success OK 
```json
{
"status":"OK",
"detail":{
"33f037a68d18457ca8f92fdd1b5877cd":{
"title":"Learning-jquery-in-30-minutes tes 12.11.2014",
"thumbnail":"",
"file_size":1475263,
"create_date":"2014/12/11 18:30:32",
"be_contents_id_prn":"933263fc950848a98124a40d49db40ec",
"last_modify_date":"2014/12/11 18:30:32",
"status":1,
"description":"",
"be_contents_id":"9aabd185dfb249e4bcafdafca5f27470",
"type":1,
"file_name":"Learning-jquery-in-30-minutes.pdf"
}
}
}
```
ERROR
Lack of request parameter
```json
{
  "status":"InputParameterError",
  "status_desc":"Required input parameters were not found"
}
```

