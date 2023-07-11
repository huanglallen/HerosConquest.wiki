# Database Schema and Backend Routes

## Database Schem
![27084e6d73dfa242505a80696bc5779b](https://github.com/huanglallen/HerosConquest/assets/115672875/cbb73b2b-c3fa-44a6-93d0-208004fa3dd1)

## Backend Routes

 ### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
GET /api/auth/

Returns the information for the logged in user
`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

`GET /api/heroes/userId`
* Gets all the heroes that belong to the user

`POST /api/heroes/create`
* Creates a new hero for the logged-in user

`PUT /api/heroes/heroId`
* Updates the 

