# Users

A user represents a web application user. This can be a parking company, municipality or municipal police employee. 


## User login

### Description
Post user credentials to retrieve the authentication token.

* **Resource URI**: /login
* **HTTP Req type**: POST
* **Req Content Type**: application/x-www-form-urlencoded
* **Res Content Type**: application/json

### Request Body

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| email| String| User email |
| password| String| User password |

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Token</li></ul> | Returns the user’s authentication token |
| 404 Not Found | <ul><li>Message</li><li>Code</li></ul> | Resource cannot be found |

## User registration

### Description
Registers a new user

* **Resource URI**: /users
* **HTTP Req type**: POST
* **Req Content Type**: application/x-www-form-urlencoded
* **Res Content Type**: application/json

### Request Body

| Parameter  | Type | Description |
| ------------- | ------------- |------------- |
| name| String| User name|
| surname| String| User surname|
| email| String| User email|
| role| String| User role: <ul><li>Municipality</li><li>ParkingCompany</li><li>Police</li></ul>|
| company| String| User company (Only if user is a parking company employee) |
| password| String| User password |

### Response Body

| HTTP Res Code | Structure | Description |
| ------------- | ------------- |------------- |
| 200 OK| <ul><li>Token</li><li>Message</li><li>Code</li></ul> | User has been successfully registered. Returns the user’s authentication token |
| 422 Unprocessable Entity | <ul><li>Message</li><li>Code</li></ul> | User already exists |

