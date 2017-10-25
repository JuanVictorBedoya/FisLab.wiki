# REST API DOCUMENTATION
The back-end API layer

## Account services
This is the main routes that user can signin, signup and view profile

### Signup for new user
***

**Title:**

    Create

**URL:**

    /api/account/create

**Method:**

    POST

**Data Params:**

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