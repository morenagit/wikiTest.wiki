# Parkings

A parking represents a single parking spot owned by a parking company.


## GET /companies/:name/parkings

### Description
Retrieves all the parking spots of a specific company.

* **Resource URI**: /companies/:name/parkings
* **HTTP Req type**: GET
* **Res Content Type**: application/json

### Path parameters

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name  | String  | Name of the company that manages the parking spots |

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Content</li><li>Message</li></ul> | Returns the list of parkings of the company |
| 404 Not found| <ul><li>Message</li></ul> | The resource cannot be found |
| 401 Unauthorized| <ul><li>Message</li></ul> | Invalid or missing authorization token |

### Example
```
GET /api/companies/Company1/parkings

{
    "code": "200",
    "status": "success",
    "message": "Resource successfully retrieved",
    "content": [
        {
            "location": {
                "type": "Point",
                "coordinates": [
                    13.069174,
                    43.139802
                ]
            },
            "plate": null,
            "handicap": false,
            "indoor": false,
            "price": 2,
            "company": "Company1",
            "isApproved": true,
            "isUsable": true,
            "_id": "5e2494b12681366ecc4d2c06",
            "id": 1,
            "address": "Madonna delle Carceri",
            "city": "Camerino",
            "isFree": true
        },
        {
            "location": {
                "type": "Point",
                "coordinates": [
                    13.068363,
                    43.13937
                ]
            },
            "plate": null,
            "handicap": false,
            "indoor": false,
            "price": 2,
            "company": "Company1",
            "isApproved": true,
            "isUsable": true,
            "_id": "5e2494b12681366ecc4d2c16",
            "id": 2,
            "address": "Madonna delle Carceri",
            "city": "Camerino",
            "isFree": true
        }
    ]
}
```

## GET /companies/:name/parkings/:id

### Description
Retrieves a parking spot of a specific company.

* **Resource URI**: /companies/:name/parkings/:id
* **HTTP Req type**: GET
* **Res Content Type**: application/json

### Path parameters

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name  | String  | Name of the company that manages the parking spot |
| id | Int | Id of the parking spot |

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Content</li><li>Message</li></ul> | Returns the requested parking spot |
| 404 Not found| <ul><li>Message</li></ul> | The resource cannot be found |
| 401 Unauthorized| <ul><li>Message</li></ul> | Invalid or missing authorization token |

### Example
```
GET /api/companies/Company1/parkings/1
{
    "code": "200",
    "status": "success",
    "message": "Resource successfully retrieved",
    "content": {
        "location": {
            "type": "Point",
            "coordinates": [
                13.069174,
                43.139802
            ]
        },
        "plate": null,
        "handicap": false,
        "indoor": false,
        "price": 2,
        "company": "Company1",
        "isApproved": true,
        "isUsable": true,
        "_id": "5e2494b12681366ecc4d2c06",
        "id": 1,
        "address": "Madonna delle Carceri",
        "city": "Camerino",
        "isFree": true
    }
}
```