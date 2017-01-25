Authentification user : SIGN IN
===
*Permet de se connecter à l'API*

REQUEST
---
    POST /auth/signin HTTP/1.1
    Host: localhost:1337
    Cache-Control: no-cache

    {
        "email":"mcaboche@test.com",
        "password":"azertyuiop"
    }
RESPONSE
---
### SUCCESS : 200 - OK

    {
    "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7InVzZXJuYW1lIjoibWNhYm9jaGUiLCJmaXJzdE5hbWUiOiJNYXhpbWUiLCJlbWFpbCI6Im1jYWJvY2hlQHRlc3QuY29tIiwiY3JlYXRlZEF0IjoiMjAxNy0wMS0yNVQxMzoyNTo0Mi41NTZaIiwidXBkYXRlZEF0IjoiMjAxNy0wMS0yNVQxMzoyNTo0Mi41NTZaIiwiaWQiOiI1ODg4YTc1NjFlMDM4NjY4MmE5MGIzYjMifSwiaWF0IjoxNDg1MzUwNzUzLCJleHAiOjE0ODU0MzcxNTMsImF1ZCI6InBsYW5pdHBva2VyLmNvbSIsImlzcyI6InBsYW5pdHBva2VyLmNvbSJ9.MiM_5171l6pfhZF-TsAiIfoUo0mFXq_PTueok9_LwF_K3S-OMgw44Uwl5ZpDWZCT55jmm84-WX2-L8vQ22OqBA",
    "user": {
        "username": "mcaboche",
        "firstName": "Maxime",
        "email": "mcaboche@test.com",
        "createdAt": "2017-01-25T13:25:42.556Z",
        "updatedAt": "2017-01-25T13:25:42.556Z",
        "id": "5888a7561e0386682a90b3b3"
      }
    }

### FAIL : 401 - Unauthorized

    {
      "code": "E_WRONG_PASSWORD",
      "message": "Password is wrong",
      "data": {}
    }