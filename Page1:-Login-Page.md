## Login
### POST /login
    Request: {
        username: String
        password: String
    }
    Response: {
        studentId: long
    }

## Logout
### GET /authentication/logout/{id}
	Response: redirect to Login page