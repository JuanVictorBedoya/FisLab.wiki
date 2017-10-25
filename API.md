# REST API DOCUMENTATION
The back-end API layer

## Account services
This is the main routes that user can signin, signup and view profile

### Signup for new user

**Title:**
***

        Create
**URL:**
        /api/account/create
* **Method:** POST
* **Data Params:** `{
					firstName: { required: true, type: 'string', alphaSpace: true },
					lastName: { required: true, type: 'string', alphaSpace: true },
					email: { required: true, email: true },
					company: { type: 'string', alphanumeric: true },
				}`