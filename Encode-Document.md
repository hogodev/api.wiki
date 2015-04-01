### Encode document API
URL: http://avalanche.hogodoc.com/HoGo/api/v1/StartEncoding

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
|QueueID|	string	|(Required) QueueID from UploadDocument API|
|Title	|string	|(Required) Document title|
|Description	|string	|(Optional) Document description|
|SessionID	|string|The Token authentication return by Login API|




### Response example
Success OK 
```json
{
  "status":"OK"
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
