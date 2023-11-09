
## HTML
* GET / - StaticPagesController#FrontendIndex
## API Endpoints
### <code>users<code>
* POST /api/users - sign up
### <code>session<code>
* GET /api/session - restore session
* POST /api/session - log in
* DELETE /api/session - log out
### <code>reviews<code> 
* GET /api/reviews - returns reviews of the business
* GET /api/reviews /:id - returns a review
* POST /api/reviews - creates a review
* PATCH /api/reviews /:id - edit a review
* DELETE /api/reviews /:id - remove a review
### <code>businesses<code>
* GET /api/businesses- returns businesses
* GET /api/businesses/:id - shows a business