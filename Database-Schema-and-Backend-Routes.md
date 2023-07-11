# Database Schema and Backend Routes

## Database Schema

![1b1dfc05c432d358d35ee41c71b0e907](https://github.com/huanglallen/HerosConquest/assets/115672875/30610a11-f55f-4f64-9e56-ee98bd3f424a)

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