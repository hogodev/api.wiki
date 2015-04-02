### Check Encode Status document API
URL: https://www.hogodoc.com/HoGo/api/v1/CheckEncodeStatus

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
|QueueID|	string	|(Required) QueueID from UploadDocument API|
|SessionID	|string|The Token authentication return by Login API|


### Response example
Success OK 
```json
{
   "document_id":"0123456789abcdef0123456789abcdef", "status":"OK"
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

Other Status
```json
{
  "status":1,
  "status_desc":"Document is still waiting for encode"
}
```

1.	Obtain a record from EncodeQueue using queue_id
2.	When the Status is 1, respond that the document is still waiting for encode
3.	When the Status is  2, respond that the document is still being encoded
4.	When the Status is 3 (Finish), return DocumentID
5.	When the Status is 4 (Error) indicate that there was an error
6.	When the Status is either 3 or 4, remove a record from EncodeQueue
