### The Flow 
![](https://dl.dropboxusercontent.com/u/60741137/historyapi.png)

### 1 GetAllHistory API
URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetAllHistory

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

### 2 GetPackageDistributionHeader API
(To get all doucument & recipient in each package)
URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetPackageDistributionHeader
### Post Param example

```
SessionID:e1873cce2cc040768f5d0f48249aebaf
PackageID:25e19385971b42f28b13209b778f58cb
```

### Response example
Success OK 

```json
{
    "status": "OK",
    "package_id": "25e19385971b42f28b13209b778f58cb",
    "documents": [
        {
            "id": "9c84da87116649b9941f281cea1c7e3f",
            "title": "TestFileLarge",
            "status": 1,
            "type": 2
        },
        {
            "id": "37691484173a45eba4fc29cfff12c668",
            "title": "TestFileLarge (revision 2)",
            "status": 1,
            "type": 2
        },
        {
            "id": "70525641ffe6413299ddd458ba1812d3",
            "title": "TestFileLarge (revision 3)",
            "status": 1,
            "type": 2
        }
    ],
    "recipients": [
        {
            "id": "1c755f79c2b0438d891155ee75a3be43",
            "email": "dhvan@tma.com.vn",
            "name": "New Recipient",
            "status": 1
        },
        {
            "id": "d7314c4010da4994ba7ae51be7191d73",
            "email": "kahuy@yopmail.com",
            "name": "Kieu Huy",
            "status": 1
        }
    ]
}
```

### 3 GetPackageDistributionDetail API
(To get all doucument & recipient in each pakage include status open)
URL:http://avalanche.hogodoc.com/HoGo/api/v1/GetPackageDistributionDetail
### Post Param example

```
SessionID:e1873cce2cc040768f5d0f48249aebaf
PackageID:25e19385971b42f28b13209b778f58cb
```

### Response example
Success OK 

```json
{
    "status": "OK",
    "detail": {
        "9c84da87116649b9941f281cea1c7e3f": {
            "1c755f79c2b0438d891155ee75a3be43": {
                "id": "1c755f79c2b0438d891155ee75a3be43",
                "status": 1,
                "num_of_download": 2,
                "be_download_id": "425381832db04ef98c9f5ca8162c756f",
                "create_date": "2014/09/18 14:19:09",
                "opened_status": 1,
                "opened_date": "2014/09/18 14:27:04"
            },
            "d7314c4010da4994ba7ae51be7191d73": {
                "id": "d7314c4010da4994ba7ae51be7191d73",
                "status": 1,
                "num_of_download": 2,
                "be_download_id": "f3752185d054423caf439fceda1a98bc",
                "create_date": "2014/09/18 14:19:09",
                "opened_status": 0,
                "opened_date": null
            }
        },
        "37691484173a45eba4fc29cfff12c668": {
            "1c755f79c2b0438d891155ee75a3be43": {
                "id": "1c755f79c2b0438d891155ee75a3be43",
                "status": 1,
                "num_of_download": 0,
                "be_download_id": "dba7a44d18a7430a95b3e96ddf73bfd4",
                "create_date": "2014/09/19 17:04:38",
                "opened_status": 1,
                "opened_date": "2014/09/19 17:06:04"
            },
            "d7314c4010da4994ba7ae51be7191d73": {
                "id": "d7314c4010da4994ba7ae51be7191d73",
                "status": 1,
                "num_of_download": 0,
                "be_download_id": "1ed126551e174dc9b557d323f4d85760",
                "create_date": "2014/09/19 17:04:38",
                "opened_status": 0,
                "opened_date": null
            }
        },
        "70525641ffe6413299ddd458ba1812d3": {
            "1c755f79c2b0438d891155ee75a3be43": {
                "id": "1c755f79c2b0438d891155ee75a3be43",
                "status": 1,
                "num_of_download": 0,
                "be_download_id": "4e94d556d52b4f999e46a6625d496dc0",
                "create_date": "2014/09/19 17:14:38",
                "opened_status": 1,
                "opened_date": "2014/09/19 17:17:48"
            },
            "d7314c4010da4994ba7ae51be7191d73": {
                "id": "d7314c4010da4994ba7ae51be7191d73",
                "status": 1,
                "num_of_download": 0,
                "be_download_id": "ad3f8dd7e5294341a0d2d2b82da25b67",
                "create_date": "2014/09/19 17:14:38",
                "opened_status": 0,
                "opened_date": null
            }
        }
    }
}
```

### GetDistributionStatus API
(To check open document status by DownloadID)
URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetDistributionStatus
### Post Param example

```
SessionID:e1873cce2cc040768f5d0f48249aebaf
DownloadID:1ed126551e174dc9b557d323f4d85760
```
### Response example
Success OK 
```json
{"status": "OK","open":" false"}
```