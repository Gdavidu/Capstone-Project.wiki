# Database Schema and Backend Routes

![image](https://github.com/Gdavidu/Capstone-Project/assets/122952720/1b693eea-9014-4ee3-bc43-37e29dd0abca)


# Backend Routes


## Users
#### GET <code>/api/users/</code>
* Returns the information for all users
#### GET <code>/api/users/:id</code>
* Returns the information for one user

## Sessions
#### GET <code>/api/auth/</code>
* Returns the information for the logged in user
#### POST <code>/api/auth/signup</code>
* Signs a new user up
#### POST <code>/api/auth/login</code>
* Logs in a user
#### DELETE <code>/api/auth/</code>
* Logs out a user

## Businesses
#### GET <code>/api/businesses</code>
* Returns the information for all businesses
#### POST <code>/api/businesses</code>
* Creates a new business
#### GET <code>/api/businesses/:id</code>
* Returns the information for one business
#### PUT <code>/api/businesses/:id</code>
* Edits the information for one business
#### DELETE <code>/api/businesses/:id</code>

* Deletes a business
## Reviews
#### GET <code>/api/reviews</code>
* Returns the information for all reviews
#### POST <code>/api/reviews</code>
* Creates a new review
#### GET <code>/api/reviews/:id</code>
* Returns the information for one review
#### PUT <code>/api/reviews/:id</code>
* Edits the information for one review
#### DELETE <code>/api/reviews/:id</code>
* Deletes a review