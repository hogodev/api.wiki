## 1. Create Package API
Create a Package that register document license to recipients
URL:  https://www.hogodoc.com/HoGo/api/v1/CreatePackage

METHOD: POST
### POST param
|Name|Data Format|Description|
|:----|:----|:----|
|Documents|string(Required) |DocumentIDs separated by ‘,’ |
|Method| int |default value 1|
|SessionID|	string |SessionID return from login API|
|Recipients|	string	|(Required) E-mail addresses separated by ‘,’|
|Printing	|true, false|	(Optional) Document printable or not, default: false|
|LocalCopies|	number of 1 - 10	|(Optional) Number of shared by Cloud Library, default:2|
|Folder	|string ( < 32 bytes)	|(Optional) Document label name in UTF8 encoding, default: empty|
|DocumentExpiryDate|	“yyyy/mm/dd hh:mm:ss”	|(Optional) Document expiry date after downloaded.|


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

## Send email notification
## 2. SendPackageNotice API (for send email notification)
URL:  https://www.hogodoc.com/HoGo/api/v1/SendPackageNotice

METHOD: POST
### POST param
|Name|Data Format|Description|
|:----|:----|:----|
|PackageID|	string	|(Required) Package id|
|EmailAddress	|string	|(Required) E-mail addresses separated by ‘,’|
|Subject	|string	|(Optimal) E-mail message subject|
|Message	|string	|(Optional) E-mail message body|
|SessionID|	string 	|SessionID return from login API|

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
