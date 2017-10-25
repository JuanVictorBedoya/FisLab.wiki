# REST API DOCUMENTATION
The back-end API layer

## Account services
This is the main routes that user can signin, signup and view profile

### Signup for new user
***

**Title**

    Create

**URL**

    /api/account/create

**Method**

    POST

**Data Params**

```json
{
    "firstName": { "required": true, "type": "string" },
    "lastName": { "required": true, "type": "string" },
    "email": { "required": true, "email": true },
    "company": { "type": "string", "alphanumeric": true },
}
```

Example

```json
{
    "firstName": "Juan Carlos",
    "lastName": "Labrandero",
    "email": "jucarlos@labrandero.com",
    "company": "Labrandero",
}
```

**Success Response**

Code: 200

Content:

```json
{
    "user":
        {
            "id": "SESION_ID",
            "status": "USER_STATUS"
        }
}
```

**Error Response**

Code: 406 NOT ACCEPTABLE

Content:

```json
{
    "status": 406,
    "message": "ERROR_MESSAGE"
}
```
## Simulation services

### Load simulation data
***

**Title**

    Show

**URL**

    /api/topics/:id/simulation/show

**Method**

    GET

**URL Params**

    Required: id=[string]

**Headers**

    Content-Type: application/json

    Authorization: Bearer<ACCES_TOKEN>

**Success Response**

Code: 200

Content:

```json
{
    "simulation": "DATA"
}
```

**Error Response**

Code: 401 UNAUTHORIZED

Content:

```json
{
    "status": 401,
    "message": "ERROR_MESSAGE"
}
```