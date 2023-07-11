# Database Schema and Backend Routes

## Database Schema
![dc209eadd206a80819a7f86089f271be](https://github.com/huanglallen/HerosConquest/assets/115672875/f6d967f0-7d07-4609-86a1-c0bae0c1743e)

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
* Gets all the heroes that belong to the 