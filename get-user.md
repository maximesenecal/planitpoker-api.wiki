User
===
*Permet récuperer la liste des utilisateur*

REQUEST
---
Ne pas oublier d'inclure le token JWT
`Authorization` `JWT jwt_user_token`

    GET /user HTTP/1.1
    Host: localhost:1337
    Content-Type: application/json
    Authorization: JWT eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7InVzZXJuYW1lIjoidGVzdHNkdWRlIiwiZW1haWwiOiJ0ZXNzdDFAdGVzdC5jb20iLCJjcmVhdGVkQXQiOiIyMDE3LTAxLTI0VDEzOjU0OjUyLjAyMFoiLCJ1cGRhdGVkQXQiOiIyMDE3LTAxLTI0VDEzOjU0OjUyLjAyMFoiLCJpZCI6IjU4ODc1Y2FjZWUwZTY2MTgxNTY5ZWY0YSJ9LCJpYXQiOjE0ODUyNjYwOTIsImV4cCI6MTQ4NTM1MjQ5MiwiYXVkIjoicGxhbml0cG9rZXIuY29tIiwiaXNzIjoicGxhbml0cG9rZXIuY29tIn0.rNVlfRhwA_UhdUCmeE2hvLKnj6Vdl9D2qnYHZO-OjCSAqJjrfVnwSg_ebuOZ3I2hRxwrWUQSsyh9B9DByLCkkg
    Cache-Control: no-cache
    Postman-Token: f10cbe78-529f-490b-eff1-4198b81f6985
    
RESPONSE
---
### SUCCESS : 200 - OK

    [
      {
        "projects": [],
        "username": "testsdude",
        "email": "tesst1@test.com",
        "createdAt": "2017-01-24T13:54:52.020Z",
        "updatedAt": "2017-01-24T13:54:52.020Z",
        "id": "58875cacee0e66181569ef4a"
      },
      {
        "projects": [],
        "username": "testsdude",
        "firstName": "Maxime",
        "email": "max@test.com",
        "createdAt": "2017-01-25T09:39:37.000Z",
        "updatedAt": "2017-01-25T09:39:37.000Z",
        "id": "58887259c302d4f02939ec02"
      },
      {
        "projects": [],
        "username": "mcaboche",
        "firstName": "Maxime",
        "email": "mcaboche@test.com",
        "createdAt": "2017-01-25T13:25:42.556Z",
        "updatedAt": "2017-01-25T13:25:42.556Z",
        "id": "5888a7561e0386682a90b3b3"
      }
    ]

### FAIL : 401 - Unauthorized

    {
      "code": "E_UNAUTHORIZED",
      "message": "No auth token",
      "data": {}
    }