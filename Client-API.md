# 1. Client

## [x] 1.1 Get Client list
    GET /api/v1/client/list?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "client": [
            {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "clientCode":"card2u",
                "clientName":"Card2U Client",
                "email":"card2u@ecartstudio.com",
                "mobile":"987654321",
                "status":true,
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