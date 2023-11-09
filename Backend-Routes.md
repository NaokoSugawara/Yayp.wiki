[Backend Routes](https://github.com/appacademy/bluebird/wiki/backend-routes#backend-routes)
[HTML](https://github.com/appacademy/bluebird/wiki/backend-routes#html)
GET / - StaticPagesController#FrontendIndex
[API Endpoints](https://github.com/appacademy/bluebird/wiki/backend-routes#api-endpoints)
[users](https://github.com/appacademy/bluebird/wiki/backend-routes#users)
GET /api/users - returns the user information of displayed chirps and for the User Search feature
POST /api/users - sign up
[session](https://github.com/appacademy/bluebird/wiki/backend-routes#session)
GET /api/session - restore session
POST /api/session - log in
DELETE /api/session - log out
[chirps](https://github.com/appacademy/bluebird/wiki/backend-routes#chirps)
GET /api/chirps - returns relevant chirps (filtered by data/params)
GET /api/chirps/:id - returns chirp
POST /api/chirps - creates a chirp
PATCH /api/chirps/:id - edit a chirp
DELETE /api/chirps/:id - remove a chirp
[likes](https://github.com/appacademy/bluebird/wiki/backend-routes#likes)
POST /api/likes - like a chirp
DELETE /api/likes/:id - unlike a chirp
Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See [Sample State](https://github.com/appacademy/bluebird/wiki/sample-state).