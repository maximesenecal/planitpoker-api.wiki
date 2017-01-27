Create a user project
===
Permet de créer un nouveau projet associé à un utilisateur

REQUEST
---
    VERBE_HTTP URL HTTP/1.1
    Authorization:JWT eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImZpcnN0TmFtZSI6Ik1heGltZSBTZW5lY2FsIiwiZW1haWwiOiJtYXhpbWUuc2VuZWNhbEBzb2dldGkuY29tIiwiY3JlYXRlZEF0IjoiMjAxNy0wMS0yNlQxNjo1NToxMC4xNjhaIiwidXBkYXRlZEF0IjoiMjAxNy0wMS0yNlQxNjo1NToxMC4xNjhaIiwiaWQiOiI1ODhhMjllZTFhNDg4NTA4MzAzMTdmOWUifSwiaWF0IjoxNDg1NTMyMzY0LCJleHAiOjE0ODU2MTg3NjQsImF1ZCI6InBsYW5pdHBva2VyLmNvbSIsImlzcyI6InBsYW5pdHBva2VyLmNvbSJ9.qcwOR8QhMdBg9YqA_H4dCcwB8rRshjj-PlqRc6Y7WdtJxuOXha9bDPEFJAH0nFoMqVD8XXDm4KVflHrDrA_rhA
     
    name:Nouveau projet
    owners:588a29ee1a48850830317f9e
RESPONSE
---
### SUCCESS : 201 - CREATED

    {
      "code": "CREATED",
      "message": "The request has resulted in a new resource being created",
      "data": {
        "name": "Nouveau projet",
        "createdAt": "2017-01-27T16:12:16.722Z",
        "updatedAt": "2017-01-27T16:12:16.726Z",
        "id": "588b7160190c75dc49958a01"
      }
    }