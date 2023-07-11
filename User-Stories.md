# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the login form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

  * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to the home page.
        * So that I can easily log out to keep my information secure.


## Businesses

### Create Businesses

  * As a logged in user, I want to be able to add new businesses to the site.
    * When I'm on the /new-business page:
      * I can fill out a form with the details of my business and submit it provided that the information is valid.
        * So that I can advertise my business on the website and interact with existing and potential customers.
      * When I enter invalid data in the create-business form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.

### Viewing Businesses

  * As a logged in or logged out user, I want to be able to view a selection of businesses on the site.
    * When I'm on the /businesses page I can see a list of five businesses per page.
      * Each business will have its name, image an description displayed.
        * I can click on any part of a particular businesses's section and be taken to the /businesses/:id page for that businesses.
  * As a logged in user, I want to be able to view all the business that I have created.
    * I can view on my own business on the page /users/:id/businesses page

### Updating Businesses

  * As a logged in user who has created a business, I want to be able to click an edit button on the /businesses/:id page or on the /businesses page in my businesses section or on the /users/:id/businesses page.
    * Clicking the edit button should lead me to a pre-populated edit-business form on the businesses/:id/edit page which I can submit to update the information that is displayed about my business.
    * When I enter invalid data in the edit-business form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Businesses

  * As a logged in user who has created a business, I want to be able to delete my business by clicking a delete button on the busineess/:id page.
    * I want to be asked for confirmation before the deletion goes through so a misclick does not result in a deletion.
    * After confirmation, I want to all traces of the deleted business to be removed from the site.

## Reviews

### Creating Reviews

  * As a logged in user I want to be able to leave a review on the page of any business (that was not created by me) of any business on the site.
    * I want to be able to click a button on the /business/:id page and be taken to a form that allows me to enter both text and a star rating.
      * If I enter invalid or insufficient information in the form I want the website to inform me of the validations I failed to pass and repopulate the form with the valid entries I provided.

### Viewing Reviews

  * As a logged in or logged out in user I want to be able to see each businesess's average star rating in the list of business's on the /businesses page.
  * As a logged in or logged out user I want to be able see a list of reviews for each business on the /businesses/:id page and each review should include text, a star rating and a date.
  * As a logged in user I want to able to see a list of reviews that I have submitted on the /users/:id/reviews page.

### Updating Reviews

  * As a logged in user I want to be able to be able to click an edit button on any review that I have submitted either in the list of reviews for a business on /businesses/:id/ or in my own list of reviews at /users/:id/reviews
    * Clicking the edit button should lead me to a pre-populated edit-review form on the reviews/:id/edit page which I can submit to update the information that is displayed about my business.
      * If I enter invalid or insufficient information in the form I want the website to inform me of the validations I failed to pass and repopulate the form with the valid entries I provided.

### Deleting Reviews

  * As a logged in user who has reviewed a business, I want to be able to delete my review by clicking a delete button on the busineess/:id page or on the /
    * I want to be asked for confirmation before the deletion goes through so a misclick does not result in a deletion.
    * After confirmation, I want to all traces of the deleted review to be removed from the site.
