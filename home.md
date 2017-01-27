# PlanItPoker - API
Afin de contribuer au wiki merci de vous appuyer sur [ce template](contribute-to-wiki)

## UTILISATEUR
- POST - /auth/signup - Permet de s'enregistrer via mail - [Lire](auth-register)
- POST - /auth/sigin - Permet de s'authentifier - [Lire](auth-signin)
- GET - /user - Permet de recuperer la liste complète des utilisateurs - [Lire](get-user)
- GET - /user/`:id` - Permet de recuperer la liste complète des utilisateurs - [Lire](get-user-id)
- DELETE - /user/`:id` - Permet de supprimer un utilisateur - [Lire](delete-user)
- PUT - /user/`:id` - Permet de mettre à jour les information d'un utilisateur - [Lire](update-user)

## PROJET
- GET - /api/project/`:id`/users - Permet de lister les utilisateurs d'un projet - [Lire](get-users-from-a-project)