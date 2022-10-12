### Base development URL: http://localhost:1337

# User Endpoints
***
### GET /ping
*Health Check* <br/>
Responds `200 OK`  if server is up and running.
***
### GET /auth-check
*Auth Check* <br/>
Responds `200 OK`  if client is authenticated on the server, `401 Unauthorized` otherwise.
***
### POST /signup
*Signup/Register new User* <br/> <br/>
Request Body:
```json
{
    "firstName": "First",
    "lastName": "Last",
    "phoneNumber": "3216549870",
    "email": "email@gmail.com",
    "password": "password",
    "role": "ADMIN" options are only: ADMIN, TEACHER or GUARDIAN. Others will trigger a bad request exception.
}
```
Responds with the new User as JSON, omitting the password.
***
### PUT /login
*Authenticates user credentials, modifies the server side session to authorize future requests* <br/> <br/>
Request Body:
```json
{
    "email": "email@gmail.com",
    "password": "password"
}
```
Responds `200 OK`  if credentials are valid, `401 Unauthorized` otherwise.
***
### PUT /logout
*Removes authentication from current session, reverting back to a guest session.* <br/>
Responds `200 OK`  if User was authenticated and now logged out, `401 Unauthorized` if User was not logged in when request was received.
***