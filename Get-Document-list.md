## Get Document list
### Post Param
URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetDocumentListDetail

METHOD: POST

|Name|Data Format|Description|
|:----|:----|:----|
SessionID|String |Authen token response from Login step |
DisplayLength| Int |Number of record return (page size for paging, ex 20)|
DisplayStart|Int| Start index of record|
sEcho| Int | Page number |
SearchString| String| (Optional) The key search|
SortType| Int| (Optional) Sort data type|

SortType values:
- 1: Title in ascending order
- 2: Title in descending order
- 3: Description in ascending order
- 4: Description in descending order
- 5: CreateDate in ascending order
- 6: CreateDate in descending order
- 7: Staus in ascending order
- 8: Status in descending order
- * Default value is 6

### JSON response
```json
{
"status":"OK",
"document_detail":[
{
"id":"383acc5bdc11429e8b4bc6c3efd74946",
"title":"DOC122214-12222014044340",
"thumbnail":"",
"file_size":586447,
"create_date":"2014/12/23 09:22:07",
"be_contents_id_prn":"cb7dd66148844268aba0ec23272c4d03",
"last_modify_date":"2014/12/23 09:22:07",
"status":1,
"description":"",
"be_contents_id":"1d9d6bfb717345999788a9d369d88e34",
"type":1,
"file_name":"DOC122214-12222014044340.pdf"
},
{
"id":"2fe8085acf14405ca6fd366c27dd21eb",
"title":"DOC122214-12222014044357",
"thumbnail":"",
"file_size":586438,
"create_date":"2014/12/23 09:22:07",
"be_contents_id_prn":"aad67106ac3941cb853c3b7b98185913",
"last_modify_date":"2014/12/23 09:22:07",
"status":1,
"description":"",
"be_contents_id":"d78ce03170c94a9ab8d1e6f781e3139f",
"type":1,
"file_name":"DOC122214-12222014044357.pdf"
},
{
"id":"a974e181909b439aa03815cb126cdc9a",
"title":"Test sample Document",
"thumbnail":"",
"file_size":60415,
"create_date":"2014/11/30 15:48:45",
"be_contents_id_prn":"992d985b4f274a5e814d1bd17d087e3e",
"last_modify_date":"2014/11/30 15:48:45",
"status":1,
"description":"",
"be_contents_id":"992d985b4f274a5e814d1bd17d087e3e",
"type":3,
"file_name":"Test sample Document.xlsx"
}
],
"sEcho":1,
"totalResult":46,
"iDisplayStart":0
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