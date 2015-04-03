### GetAllHistory API
URL: https://www.hogodoc.com/HoGo/api/v1/GetAllHistory

METHOD: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
SessionID|String |Authen token response from Login step |
DisplayLength| Int |Number of record return (page size for paging, ex 20)|
DisplayStart|Int| Start index of record|
sEcho| Int | Page number |
Type| String| 405,406,407,411,412|
StartDate| String| Start date: Example format 01/01/1970 00:00:00|
StopDate| String| To date, ex: 09/21/2014 23:59:59|

### Response example
Success OK 
```json
{
    "status": "OK",
    "history_detail": [
        {
            "historyID": "48b1aba9d5454af4955ff5871e48f381",
            "historyType": 411,
            "packID": "25e19385971b42f28b13209b778f58cb",
            "documentName": "TestFileLarge",
            "recipientName": "New Recipient",
            "createDate": "2014/09/18 14:19:09",
            "point": 2,
            "paymentType": 0,
            "total": 269
        },
        {
            "historyID": "615b10d0ac4d4561a4eaca87edb6bfe4",
            "historyType": 411,
            "packID": "3e2ef3712985458885b94db979d48349",
            "documentName": "Executive Bloggers2007",
            "recipientName": "New Recipient",
            "createDate": "2014/09/16 14:39:16",
            "point": 2,
            "paymentType": 0,
            "total": 269
        }
    ],
    "sEcho": 2,
    "totalResult": 269
}
```

##### History Type description 
|Type|Description|
|:----|:----|
|100|Package is created|
|101|Package is updated|
|102|Package is deleted|
|200|Document is added|
|201|Document is updated|
|202|Document is deleted|
|300|Recipient is added|
|301|Recipient is updated|
|302|Recipient is deleted|
|400|Recipient is created|
|401|User info is updated|
|402|User is deleted|
|403|User login|
|404|User logout|
|405|User send a package directly|
|406|User create a link(non downloadable)|
|407|User create a link(downloadable)|
|408|User purchased points|
|409|User acquired free points(initial points)|
|410|User acquired free points(referral program)|
|411|User create Link (Specify recipient)|
|412|User create Link (Anonymous link)|
|600|HoGo points run out|
|601|Document is viewed online|
|602|Document is downloaded|
|603|Document expired|
|604|Link expired|
|605|Link downloaded reached maximum download|





