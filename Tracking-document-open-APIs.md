### 1. GetPackageDistributionDetail API
To get all documents & recipients in each package include open status
URL:http://avalanche.hogodoc.com/HoGo/api/v1/GetPackageDistributionDetail

Method: POST

### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
SessionID	|string	|Token return from Login API|
PackageID	|string	|PackageID from create Package API|

### Response structure

opened_status=1 (Opened), opened_status=0 (Not opened yet)

```json
{
  "status":"OK",
  "detail":{
    "document_id1":{
      "recipient_id1":{
          "id": "recipient_id1",
          "status": 1,
          "num_of_download": 2,
          "be_download_id": "425381832db04ef98c9f5ca8162c756f",
          "create_date": "2014/09/18 14:19:09",
          "opened_status": 1,
          "opened_date": "2014/09/18 14:27:04"   
    }, 
      ....
    },
    "document_id2":{
      "recipient_id2":{
          "id": "recipient_id1", 
          "status": 1,
          "num_of_download": 2,
          "be_download_id": "425381832db04ef98c9f5ca8162c756f",
          "create_date": "2014/09/18 14:19:09",
          "opened_status": 1,
          "opened_date": "2014/09/18 14:27:04"   
}, 
      ....
    },
    ...
  }
}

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

### 2. GetDistributionStatus API
To check open document status by DownloadID

URL: http://avalanche.hogodoc.com/HoGo/api/v1/GetDistributionStatus

Method: POST
### Post Param

|Name|Data Format|Description|
|:----|:----|:----|
SessionID	|string	|Token return from Login API|
DownloadID	|string	|be_download_id from GetPackageDistributionDetail API|

### Response example
Success OK 
```json
   {
     "status": "OK",
     "open":" false"
   }
```