## Update Package API
Update and existed package document license 
URL:  https://www.hogodoc.com/HoGo/api/v1/UpdatePackage

METHOD: POST
### POST param
|Name|Data Format|Description|
|:----|:----|:----|
|PackageID	|String	|(Required)|
|LinkExpiryDate	|“yyyy/mm/dd hh:mm:ss”|	(Optional) When it is not specified, maintain the current value.|
|LocalCopies	|Number of 1 - 10|	(Optional) When it is not specified, maintain the current value.|
|EnablePassword	|true, false	|(Optional) When it is not specified, maintain the current value.|
|Password	|String of 6 or less characters| (Optional) When it is not specified, maintain the current value.|
|Downloadable	|true, false|	(Optional) When it is not specified, maintain the current value.|
|DocumentExpiryDate|	“yyyy/mm/dd hh:mm:ss”	|(Optional) When it is not specified, maintain the current value.|
|MaxDownloads|	Number of 1 - 999|	(Optional) When it is not specified, maintain the current value.|



### JSON response
```json
{
  "status":"OK"
}
```
Error
```json
{
  "status":"InputParameterError", "status_desc":""
}
```