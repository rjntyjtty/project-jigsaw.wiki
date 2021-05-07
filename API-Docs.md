# Jigsaw REST API Documentation

### Create User

- description: signup as a new user
- request: `POST /signup/`
    - content-type: `application/json`
    - body: object
      - email: (string) the email of user
      - password: (string) the password of user
      - firstname: (string) the first name of user
      - lastname: (string) the last name of user
- response: 200
    - content-type: `application/json`
    - body: user (email) signed up
- response: 409
    - content-type: `application/json`
    - body: An account already exists with email: (email)

```
$ curl -X POST
       -H "Content-Type: `application/json`"
       -d '{"email":"sally@email.com", "password":"bigredbeans", "firstname":"Sally", "lastname":"Somally"}
       https://project-jigsaw.herokuapp.com/signup/'
```

### Log In As User

- description: log in as a user, storing user in session
- request: `POST /signin/`
    - content-type: `application/json`
    - body: object
      - email: (string) the email of the user
      - password: (string) the password of the user
- response: 200
    - content-type: `application/json`
    - body: user (email) signed in
- response: 401
    - content-type: `application/json`
    - body: access denied

```
$ curl -X POST
       -H "Content-Type: `application/json`"
       -d '{"email":"sally@mail.com", "password":"bigredbeans"}
       https://project-jigsaw.herokuapp.com/signin/'
```

### Sign Out

- description: sign out of a user, removes user from session
- request: `GET /signout/`
- response: 200
    - content-type: `application/json`
    - body: redirect

```
$ curl https://project-jigsaw.herokuapp.com/signout/
```

### Get Current User
- description: get current logged in user
- request: `GET /api/current_user`
- response: 200
    - content-type: `application/json`
    - body: object
      - _id: (string) the email of user
      - salt: (string) the salt for the password
      - saltedHash: (string) the salted hash for the password
      - firstname: (string) the first name of user
      - lastname: (string) the last name of user
- response: 404
    - content-type: `application/json`
    - body: Currently signed out

```
$ curl https://project-jigsaw.herokuapp.com/current_user/
```

### Create Project

- description: create a new project given a title
- request: `POST /api/projects`
    - content-type: `application/json`
    - body: object
      - title: (string) the title of the project
- response: 200
    - content-type: `application/json`
    - body: object
      - _id: (string) the id of the new project
      - users: (list) list of users for the project
      - title: (string) the title of the project
      - code: (string) the code for the project
``` 
$ curl -X POST 
       -H "Content-Type: `application/json`" 
       -d '{"title":"hello world"} 
       https://project-jigsaw.herokuapp.com/project/'
```

### Get Project

- description: retrieve project by id
- request: `GET /api/projects/:id`
- response: 200
    - content-type: `application/json`
    - body: object
      - _id: (string) the id of the new project
      - users: (list) list of users for the project
      - title: (string) the title of the project
      - code: (string) the code for the project
- response: 204
    - body: project :id does not exist

``` 
$ curl https://project-jigsaw.herokuapp.com/api/projects/jed5672jd90xg4awo789/
``` 

### Get User Projects

- description: retrieve projects saved by the user
- request: `GET /api/projects?user=sally@suzie.com`
- response: 200
    - content-type: `application/json`
    - body: list of objects
      - _id: (string) the id of the project
      - users: (list) list of users for the project
      - title: (string) the title of the project
      - code: (string) the code for the project
- response: 409
    - body: Account does not exist: (user)

``` 
$ curl https://project-jigsaw.herokuapp.com/api/projects?user=sally@suzie.com
``` 

### Update Project

- description: update project contents
- request: `PATCH /api/projects/:id`
    - content-type: `application/json`
    - body: object
      - user: (string) new user to be added, uses current logged in user if blank
      - code: (string) the new code content of the project
- response: 200
    - content-type: `application/json`
    - body: object
      - _id: (string) the id of the project
      - users: (list) list of users for the project
      - title: (string) the title of the project
      - code: (string) the code for the project
- response: 204
    - body: project :id does not exist
  
``` 
$ curl -X PATCH 
       -H 'Content-Type: application/json'
       -d '{"user":"susan@suzie.com","code":"var createScene..."} 
       https://project-jigsaw.herokuapp.com/api/projects/jed5672jd90xg4awo789/'
```

### Delete User From Project

- description: delete currently logged in user from users list of a project given project id
- request: `DELETE /api/projects/:id`
- response: 200
    - content-type: `application/json`
    - body: User (current_user) removed from :id
- response: 204
    - body: No project exists at :id

``` 
$ curl -X DELETE
       https://project-jigsaw.herokuapp.com/api/projects/HappyThunderFox
``` 