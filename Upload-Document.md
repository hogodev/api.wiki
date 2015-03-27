### Upload document API
URL: http://avalanche.hogodoc.com/HoGo/api/v1/UploadDocument?SessionID={sessionid}

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
|SessionID	|string|The Token authentication return by Login API|
|File|multipart/form-data| (Required) file data.|




### Response example
Success OK 
```json
{
   "queue_id":"0123456789abcdef0123456789abcdef", 
   "title":"Document Title", 
   "status":"OK"
}
```
ERROR

```json
{
  "status":"InvalidFileFormat",
  "status_desc":"Uploaded file format is not supported"
}
```

```json
{
  "status":"ProtectedPdfFile",
  "status_desc":"Uploaded PDF file is protected by password"
}
```

```json
{
  "status":"MaxFileSizeExceeded",
  "status_desc":"Max file size exceeded."
}
```