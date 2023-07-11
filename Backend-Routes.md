# Database

![db_diagram](https://github.com/rbarbalat/Gulp/assets/124331983/aed44b7f-21d3-48ba-809d-8c3f31139e87)

# Backend Routes

## Users

## Session

<p>GET /api/auth/</p>

* Returns the information for the logged in user.

<p>POST /api/auth/signup</p>

* Signs a new user up

<p>POST /api/auth/login</p>

* Logs in a user

<p>GET /api/auth/logout</p>

* Logs out a user

## Businesses

<p>GET /api/businesses/</p>

* Returns a list of all businesses

<p>GET /api/businesses/:id</p>

* Returns a single business

<p>GET /api/businesses/current</p>

* Returns a list of all businesses belonging to the current user

<p>GET /api/businesses/:id/images</p>

* Returns a list of all the images for a single business

<p> GET /api/businesses/current/reviewed</p>

* Returns a list of all the businesses reviewed by the current user

<p>POST /api/businesses/<p>

* Creates a new business, including preview and non preview images

<p>PATCH /api/businesses/:id<p>

* Updates a single business, including non preview images

<p>DELETE /api/businesses/:id</p>

* Deletes a business

## Reviews

<p>GET /api/businesses/:id/reviews</p>

* Returns a list of all reviews for a business

<p>GET /api/reviews/:id</p>

* Returns a single review

<p>GET /api/reviews/:id/images</p>

* Returns a list of images belonging to a single review

<p>GET /api/reviews/current</p>

* Returns a list of all reviews made by the the current user

<p>POST /api/reviews/<p>

* Creates a new review, including optional images

<p>PATCH /api/reviews/:id<p>

* Updates a single review including optional images

<p>DELETE /api/reviews/:id</p>

* Deletes a review