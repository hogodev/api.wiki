### Check Encode Status document API
URL: http://avalanche.hogodoc.com/HoGo/api/v1/CheckEncodeStatus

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