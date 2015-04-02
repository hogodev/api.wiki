## Register document license to recipients by Package
## 1. Create Package API
URL:  https://www.hogodoc.com/HoGo/api/v1/CreatePackage

METHOD: POST
### POST param
|Name|Data Format|Description|
|:----|:----|:----|
|Documents|string(Required) |DocumentIDs separated by ‘,’ |
|Method| int |default value 1|
|SessionID|	string |Authen Token return from login API|
|Recipients|	string	|(Required) RecipientIDs separated by ‘,’|
|Printing	|true, false|	(Optional) Document printable or not, default: false|
|Editable	|true, false|	(Optional) Document editable or not, default: false|
|LocalCopies|	number of 1 - 10	|(Optional) Number of shared by Cloud Library, default:2|
|Folder	|string ( < 32 bytes)	|(Optional) Document label name in UTF8 encoding, default: empty|
|DocumentExpiryDate|	“yyyy/mm/dd hh:mm:ss”	|(Optional) Document expiry date after downloaded.|
|LinkExpiryDate|	“yyyy/mm/dd hh:mm:ss”	|(Optional) Link expiry date.|
|Downloadable|	true/false	|(Optional) Downloadable or not, default: false|
|MaxDownloads|	number of 1 - 999 |(Required) Maximum number of download documents.|
|Password|	string of 6 or more characters	|(Optional) Password to open link page, default: none|


### JSON response
```json
{
  "package_id":"0123456789abcdef0123456789abcdef", "status":"OK"
}
```
Error
```json
{
  "status":"InputParameterError", "status_desc":""
}
```