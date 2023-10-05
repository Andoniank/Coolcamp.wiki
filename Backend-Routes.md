## API Endpoints

### Users
* `GET /api/users/:id` - returns a users profile information
* `POST /api/users` - sign up

### Session
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Campsites
* `GET /api/campsites` - returns a campsite index page information, with campsites filtered by search criteria
* `GET /api/campsites/:id` returns a campsites show page information

### Sub-Campsites
* `GET /api/sub_campsites` - returns a sub_campsites index page information which will be displayed on a campsite show page
* `GET /api/sub_campsites/:id` - returns a sub_campsite show page information 

### Reservations
* `GET /api/reservations` - returns a reservations index page with all relevant information
* `GET /api/reservations/:id` - returns information on a particular reservation
* `POST /api/reservations` - create a reservation
* `DELETE /api/reservations/:id` - delete a reservation
* `PATCH /api/reservations/:id` - edit a reservation

### Reviews
* `GET /api/reviews` - returns all campsites' review information
* `GET /api/reviews/:id` - returns information on a particular review
* `POST /api/reviews` - create a review
* `DELETE /api/reviews/:id` - delete a review
* `PATCH /api/reviews/:id` - edit a review

### Favorites
* `GET /api/favorites` - see all favorites for the logged in user
* `POST /api/favorites` - favorite a campsite
* `DELETE /api/favorites/:id` - delete a favorite

