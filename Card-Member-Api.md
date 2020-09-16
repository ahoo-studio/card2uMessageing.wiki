# 3. Card Member

## [x] 3.1 Get Card Member list
    GET /api/v1/cardMember/list?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Card list|Yes | 0 | Yes
| limit |Maximum page of Card list|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "cardMember": [
            {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "cardKey":"-M5zbKvgf-QIbPGo6HL0",
                "userID":"Ue163f2e8fb15a31c8597554e009f32f5",
                "expire":"2020-09-16T22:35:30Z",
                "mobile":"987654321",
                "status":true,
                "title":"",
                "firstName":"",
                "lastName":"",
                "address":"",
                "dateOfBirth":"",
                "gender":"",
                "email":"",
                "mobile":"",
                "nationalID":"",
                "V1":"",
                "V2":"",
                "V3":"",
                "V4":"",
                "V5":"",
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

## [x] 3.2 Get Card Member Detail
    GET /api/v1/cardMember/{id:string}

### Returns:
```json
{
    "data": {
        "cardMember": {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "cardKey":"-M5zbKvgf-QIbPGo6HL0",
                "userID":"Ue163f2e8fb15a31c8597554e009f32f5",
                "expire":"2020-09-16T22:35:30Z",
                "mobile":"987654321",
                "status":true,
                "title":"",
                "firstName":"",
                "lastName":"",
                "address":"",
                "dateOfBirth":"",
                "gender":"",
                "email":"",
                "mobile":"",
                "nationalID":"",
                "V1":"",
                "V2":"",
                "V3":"",
                "V4":"",
                "V5":"",
                "updated_at": "2020-09-16T22:35:30Z"
            },
    "isSuccess": true
}
```

## [x] 3.3 Add Card Member 
    POST /api/v1/cardMember/add
### Form data:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| clientKey| |No|
| cardKey| |No|
| userID| |No|
| expire| |No|
| status| |No|
| title| |No|
| firstName| |No|
| lastName| |No|
| address| |No|
| dateOfBirth| |No|
| gender| |No|
| email| |No|
| mobile| |No|
| nationalID| |No|
| V1| |No|
| V2| |No|
| V3| |No|
| V4| |No|
| V5| |No|


### Returns:
```json
{
    "data": {
        "cardMember": {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "cardKey":"-M5zbKvgf-QIbPGo6HL0",
                "userID":"Ue163f2e8fb15a31c8597554e009f32f5",
                "expire":"2020-09-16T22:35:30Z",
                "mobile":"987654321",
                "status":true,
                "title":"",
                "firstName":"",
                "lastName":"",
                "address":"",
                "dateOfBirth":"",
                "gender":"",
                "email":"",
                "mobile":"",
                "nationalID":"",
                "V1":"",
                "V2":"",
                "V3":"",
                "V4":"",
                "V5":"",
                "updated_at": "2020-09-16T22:35:30Z"
            },
    "isSuccess": true
}
```

## [x] 3.4 Edit Card Member 
    POST /api/v1/cardMember/{string}
### Form data:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| clientKey| |No|
| cardKey| |No|
| userID| |No|
| expire| |No|
| status| |No|
| title| |No|
| firstName| |No|
| lastName| |No|
| address| |No|
| dateOfBirth| |No|
| gender| |No|
| email| |No|
| mobile| |No|
| nationalID| |No|
| V1| |No|
| V2| |No|
| V3| |No|
| V4| |No|
| V5| |No|


### Returns:
```json
{
    "data": {
        "cardMember": {
                "_id": "5bb772fc68efd87103266963",
                "created_at": "2020-09-16T11:22:16.859Z",
                "clientKey":"M4wJXSXEhIZJEAUDBLD",
                "cardKey":"-M5zbKvgf-QIbPGo6HL0",
                "userID":"Ue163f2e8fb15a31c8597554e009f32f5",
                "expire":"2020-09-16T22:35:30Z",
                "mobile":"987654321",
                "status":true,
                "title":"",
                "firstName":"",
                "lastName":"",
                "address":"",
                "dateOfBirth":"",
                "gender":"",
                "email":"",
                "mobile":"",
                "nationalID":"",
                "V1":"",
                "V2":"",
                "V3":"",
                "V4":"",
                "V5":"",
                "updated_at": "2020-09-16T22:35:30Z"
            },
    "isSuccess": true
}
```


## [x] 3.5 Delete Card Member
    DELETE /api/v1/cardMember/{id}
### Returns:
```json
{
    "data": {
        "message": "Success Delete"
    },
    "isSuccess": true
}
```