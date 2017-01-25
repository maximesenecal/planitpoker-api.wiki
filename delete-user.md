User
===
*Permet de supprimer un utilisateur*

REQUEST
---
    DELETE /user/58875cacee0e66181569ef4a HTTP/1.1
    Host: localhost:1337
    Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
    Authorization: JWT eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7InVzZXJuYW1lIjoidGVzdHNkdWRlIiwiZW1haWwiOiJ0ZXNzdDFAdGVzdC5jb20iLCJjcmVhdGVkQXQiOiIyMDE3LTAxLTI0VDEzOjU0OjUyLjAyMFoiLCJ1cGRhdGVkQXQiOiIyMDE3LTAxLTI0VDEzOjU0OjUyLjAyMFoiLCJpZCI6IjU4ODc1Y2FjZWUwZTY2MTgxNTY5ZWY0YSJ9LCJpYXQiOjE0ODUyNjYwOTIsImV4cCI6MTQ4NTM1MjQ5MiwiYXVkIjoicGxhbml0cG9rZXIuY29tIiwiaXNzIjoicGxhbml0cG9rZXIuY29tIn0.rNVlfRhwA_UhdUCmeE2hvLKnj6Vdl9D2qnYHZO-OjCSAqJjrfVnwSg_ebuOZ3I2hRxwrWUQSsyh9B9DByLCkkg
    Cache-Control: no-cache


    
RESPONSE
---
### SUCCESS : 200 - OK *(Genius)*

    {
      "projects": [],
      "username": "testsdude",
      "email": "tesst1@test.com",
      "createdAt": "2017-01-24T13:54:52.020Z",
      "updatedAt": "2017-01-24T13:54:52.020Z",
      "id": "58875cacee0e66181569ef4a"
    }

### FAIL : 401 - Unauthorized

    {
      "code": "E_UNAUTHORIZED",
      "message": "No auth token",
      "data": {}
    }

### FAIL : 404 - Not Found ( **à revoir** )

    No record found with the specified `id`.