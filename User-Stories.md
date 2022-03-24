## Users
### Sign-Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, a preferred password, and a password confirmation on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
    * So that I can try again without needing to refill forms I entered valid data into.
### Log-In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find button on both the /signup page and login modal to allow me to visit the site as a guest without signing up a new account or logging in as a previously made account.
  * When I'm on either the /signup page or login modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button after clicking the profile button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and remain on the same page just without the functionality of being a logged in user.
      * So that I can easily log out to keep my information secure.

## Business
### Create Businesses
* As a logged in user, I want to be able to post a new business by hitting a create business button.
  * When I'm on the `/businesses/new` page:
    * I can fill out a form with my businesses information, submit the request, and being redirected to the businesses profile page.
### Delete Business
* As a logged in user I want to be able to delete my business by clicking a delete button associated with that business.
  * When I'm on the '/businesses/:id and /businesses' pages:
    * I can click "Delete" to permanently delete a business I have posted.
### Edit Business
* As a logged in user, I want to be able to edit my business by clicking an Edit button associated with the business anywhere that business appears.
 * When I'm on the `/businesses/:id` and `/businesses` pages:
    * I can click "Edit" to make permanent changes to the business I have posted.
      * So I can fix my errors and provide further information for my business.
### Viewing Business
* As any type of user, I want to be able to view all the businesses.
  * When I am on the `/businesses` page:
    * I can view the all businesses
      * So that I can see all the created businesses and click the title to view more information.
  * When I am on the `/businesses/:id` page:
    * I can view specific business indicated by id.
      * So that I can view more information about the business or leave a review.

## Reviews
### Create Review
* As a logged in user, I want to be able to post a new review to a specific business by hitting a create review button.
  * When I'm on the `/business/:id` page:
    * I can press the create review button below the picture and the new review modal will pop up.
    * I can write and submit a new review
      * So I can review businesses I have attended and share my experience with others.
### Delete Review
* As a logged in user I want to be able to delete my review by clicking a delete button associated with that review.
  * When I'm on the `/businesses/:id` page:
    * I can click "Delete" to permanently delete an review I have posted.
      * So I can delete my review after obtaining new information about my visit.
### Edit Review
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review anywhere that review appears.
 * When I'm on the `/businesses/:id` page:
    * I can click the "Edit" button to bring up the form modal with populated information and make permanent changes to the review I have posted.
      * So I can fix my review after obtaining new information.
### Viewing Reviews
* As any type of user, I want to be able to view review associated with a business.
  * When I am on the `/businesses/:id` page:
    * I can view the reviews for a specific business.
      * So that I can see what reviews other people have posted to the current business.


# Future Additions
## Likes
### Create/Delete Likes
* As a logged in user, I want to be able to like/unlike reviews.
  * When I am on the `/businesses/:id` page:
    * I can like/unlike a review by clicking an icon/button.
      * So that I can like/unlike on the reviews I agree with or disagree with.