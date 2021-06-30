# Splash Page 

#### GET '/api/courses/:location
##### Will retrieve a small number of golf courses in the user's area.

# User Page 

#### GET '/api/user/:id'
##### Will get all relevant information to the user.

# Individual Course Page 

#### GET '/api/course/:id'
##### Will retrieve all information about that specific golf course.

#### GET '/api/reviews/:id'
##### Will get all relevant reviews to that specific golf course.

#### PUT '/api/reviews/:id'
#### POST '/api/reviews/:id'
##### A user will be able to post or edit a review that belongs to them on the course page.

#### GET '/api/tee-times/:id'
##### Will get all relevant reservations to that specific golf course.

#### PUT '/api/tee-times/:id'
#### POST '/api/tee-times/:id'
##### A user will be able to post or edit a reservation that belongs to them on the course page.


# Search Page

#### GET '/api/search/:params'
Will retrieve all relevant information to a user's search.