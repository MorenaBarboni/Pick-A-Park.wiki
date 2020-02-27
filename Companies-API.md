# Companies

A parking company manages a set of parking spots.

## GET /companies

### Description
Retrieves all the parking companies.

* **Resource URI**: /companies
* **HTTP Req type**: GET
* **Res Content Type**: application/json

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Content</li><li>Message</li><li>Code</li></ul> | Returns the list of parking companies |
| 404 Not found| <ul><li>Message</li><li>Code</li></ul> | The resource cannot be found |

### Example
```
GET /companies

{
    "code": "200",
    "status": "success",
    "message": "Resource successfully retrieved",
    "content": [
        {
            "address": {
                "street": "Via Aldo Moro 11",
                "city": "Camerino",
                "postalCode": 62032
            },
            "telephone": 3934677657,
            "_id": "5dfcaf510d38bcfb60739b69",
            "name": "Company1",
            "partitaIVA": "02011346424",
            "email": "company1@gmail.com"
        },
        {
            "address": {
                "street": "Via Aldo Moro 12",
                "city": "Camerino",
                "postalCode": 62032
            },
            "telephone": 3935577657,
            "_id": "5e2033e82681366ecc7cb75e",
            "name": "Company2",
            "email": "company2@gmail.com",
            "partitaIVA": "99913090424"
        }
    ]
}
```

## GET /companies/:name

### Description
Retrieves a specific parking company.

* **Resource URI**: /companies/:name
* **HTTP Req type**: GET
* **Res Content Type**: application/json

### Path parameters

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name  | String  | Name of the parking company |


### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Content</li><li>Message</li><li>Code</li></ul> | Returns the requested parking company |
| 404 Not found| <ul><li>Message</li><li>Code</li></ul> | The resource cannot be found |


### Example
```
GET /companies/Company1

{
    "code": "200",
    "status": "success",
    "message": "Resource successfully retrieved",
    "content": [
        {
            "address": {
                "street": "Via Aldo Moro 11",
                "city": "Camerino",
                "postalCode": 62032
            },
            "telephone": 3934677657,
            "_id": "5dfcaf510d38bcfb60739b69",
            "name": "Company1",
            "partitaIVA": "02011346424",
            "email": "company1@gmail.com"
        }
    ]
}
```
## POST /companies

### Description
Registers a new parking company. 

* **Resource URI**: /companies
* **HTTP Req type**: POST
* **Req Content Type**: application/x-www-form-urlencoded
* **Res Content Type**: application/json

### Request Body

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name| String| Parking company name |
| email| String| Parking company email|
| telephone| String| Parking company phone number|
| partitaIVA| String| Parking company P. IVA|
| city| String| Parking company city|
| street| String| Parking company address|
| postalCode| String| Parking company postal code|


### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 201 Created| <ul><li>Content</li><li>Message</li><li>Code</li></ul> | Resource has been successfully created |
| 422 Unprocessable Entity | <ul><li>Message</li><li>Code</li></ul> | Resource already exists |
| 401 Unauthorized| <ul><li>Message</li><li>Code</li></ul> | Invalid or missing authorization token |

### Example
```
POST /companies

{
    "code": "201",
    "status": "success",
    "message": "Resource successfully created",
    "content": {
        "address": {
            "street": "Via Le Mosse, 75",
            "city": "Camerino",
            "postalCode": 62032
        },
        "telephone": 73745379,
        "_id": "5e56a20b1ddc391118992071",
        "name": "Company4",
        "email": "Company4@gmail.com",
        "partitaIVA": "99913090424"
    }
}
```

## DELETE /companies/:name
### Description
Deletes a parking company. 

* **Resource URI**: /companies/:name/parkings/:id
* **HTTP Req type**: DELETE
* **Res Content Type**: application/json

### Path parameters

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name  | String  | Name of the parking company |


### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 204 No Content| | Resource has been successfully deleted |
| 404 Not found| <ul><li>Message</li><li>Code</li></ul> | The resource cannot be found |
| 401 Unauthorized| <ul><li>Message</li><li>Code</li></ul> | Invalid or missing authorization token |
