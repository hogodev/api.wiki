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
|Recipients|	string	|(Required) E-mail addresses separated by ‘,’|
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

### 2. PackageDetail API (Get Link information detail)

URL:  https://www.hogodoc.com/HoGo/api/v1/PackageDetail

Method: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
SessionID	|string	|Token return from Login API|
PackageID	|string	|PackageID from create Package API|

### Response example
Success OK 
```json
{
    "status": "OK",
    "detail": {
        "0528abb987da467b947c18b824f873b4": {
            "link_password": "",
            "status": 1,
            "link_expiry_date": "9999/12/31 23:59:59",
            "link_url": "https://www.hogodoc.com/HoGo/downloadpdf?PID\u003d0528abb987da467b947c18b824f873b4",
            "local_copies": 2,
            "downloaded": 1,
            "enable_password": 1,
            "editable": 0,
            "downloadable": 1,
            "folder": "",
            "document_expiry_date": "9999/12/31 23:59:59",
            "printable": 0,
            "create_date": "2015/04/02 09:35:17",
            "used_point": 1,
            "max_downloads": 10,
            "send_method": 3
        }
    }
}
```