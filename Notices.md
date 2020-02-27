# Notice

A notice is created when a parking company employee notifies a problematic stop to the municipal police.

## POST /notices

### Description
Creates a new notice for an invalid stop.

* **Resource URI**: /notices
* **HTTP Req type**: POST
* **Req Content Type**: application/x-www-form-urlencoded
* **Res Content Type**: application/json

### Request Body

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| stopId| String| Id of the stop |
| company| String| Company that sent the notice |
| email| String| Email of the company employee that sent the notice |

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 201 Created| <ul><li>Content</li><li>Message</li><li>Code</li></ul> | Resource has been successfully created |
| 422 Unprocessable Entity | <ul><li>Message</li><li>Code</li></ul> | The notice has been already submitted |
| 401 Unauthorized | <ul><li>Message</li><li>Code</li></ul> | Invalid or missing authorization token |

### Example
```
POST /notices

{
    "code": "201",
    "status": "success",
    "message": "Resource successfully created",
    "content": {
        "solved": false,
        "_id": "5e57d1af552640323c89a716",
        "stopId": "5e4d46325f044c111404ea9a",
        "company": "Company1",
        "sentBy": "morenaPC1@gmail.com",
        "timestamp": "2020-02-27T14:26:55.467Z"
    }
}
```