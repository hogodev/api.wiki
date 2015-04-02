## Register document license to recipients by Package
## 1. Create Package API
Create a new Package. Once the package is successfully created, it is shared using the specified method. HoGo points are deducted from the user account upon successful creation of a package. For more details on HoGo points, please see the Pricing section on the HoGo web site.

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

##### Package method value description:
- 1: Direct Send (Support PDF only), register document license and send direct to recipient's Cloud Library, recipient can view document via HoGo Viewer
- 2: Create Link Support PDF only), create a Link to view document online or download to HoGo Viewer 
- 3: Zero specify recipient(Support PDF, Excel, Word, PowerPoint), create a Link with register email license to allow recipient download document directly and open with Adobe Reader and Office
- 4: Zero anonymous(Support PDF, Excel, Word, PowerPoint), create a Link with to allow anonymous recipient download document directly and open with Adobe Reader and Office. When recipient  download document the link required to register email address.
 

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