# 2. Card

## [x] 2.1 Get Card list
    GET /api/v1/card/list?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Card list|Yes | 0 | Yes
| limit |Maximum page of Card list|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "card": [
            {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientCode":"card2u",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "cardKey":"-M5zbKvgf-QIbPGo6HL0",
                "cardName":"Card Global test",
                "cardType":"G",
                "expire": "2020-09-16T22:35:30Z",
                "limit":1000,
                "preload":false,
                "status":true,
                "V1":false,
                "V1T":"",
                "V2":false,
                "V2T":"",
                "V3":false,
                "V3T":"",  
                "V4":false,
                "V4T":"",  
                "V5":false,
                "V5T":"",  
                "address":false,
                "dateOfBirth":false,
                "gender":false,
                "email":false,
                "mobile":false,
                "nationalID":false,
                "updated_at": "2020-09-16T22:35:30Z"
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```