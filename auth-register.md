Authentification user : REGISTER
===
REQUEST
---
     POST /auth/signup HTTP/1.1
     Host: localhost:1337
     Cache-Control: no-cache
     `{
           "username":"testsdude",
           "email":"tesst1@test.com",
           "password":"tsestdude"
      }`

RESPONSE
---
### SUCCESS : 201 - CREATED


         "code": "CREATED",
         "message": "The request has resulted in a new resource being created",
         "data": {
	          "token":         "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7InVzZXJuYW1lIjoidGVzdHNkdWRlIiwiZW1haWwiOiJ0ZXNzdDFAdGVzdC5jb20iLCJjcmVhdGVkQXQiOiIyMDE3LTAxLTIzVDE0OjUyOjAzLjkzM1oiLCJ1cGRhdGVkQXQiOiIyMDE3LTAxLTIzVDE0OjUyOjAzLjkzM1oiLCJpZCI6IjU4ODYxODkzOGFhMDM2YTAxNDgxMDk2YiJ9LCJpYXQiOjE0ODUxODMxMjMsImV4cCI6MTQ4NTI2OTUyMywiYXVkIjoicGxhbml0cG9rZXIuY29tIiwiaXNzIjoicGxhbml0cG9rZXIuY29tIn0.OEdhoaPIs4PmGpZ-sREmB8xiD0qN7W5a-yxFNIqUxKoHErwJg9svKYTA9vHT1za3fZu5Kp6CLdl9mHw3Wg9AKg",
		    "user": {
		      "username": "testsdude",
		      "email": "tesst1@test.com",
		      "createdAt": "2017-01-23T14:52:03.933Z",
		      "updatedAt": "2017-01-23T14:52:03.933Z",
		      "id": "588618938aa036a01481096b"
		    }
          }
        

### FAIL 
