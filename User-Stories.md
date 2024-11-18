# User Stories

## Users

### Sign Up
-  As an unregistered and unauthorized user, I want to be able to sign-up for the website via a sign-up form.
    - When the sign up modal is visible:
        - I would like to be able to enter my email, username, and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - So that I can seamlessly access the site's functionality.
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When the login modal is visible:
        - I would like to be able to enter my email or username and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the lob-up form.
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the log-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login modals to allow me to visit the site as a guest without signing up or logging in.
    - When either the signup or login modals are visible: 
        - I can click on a Demo User button to log me in and allow me access as a normal user.
        - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to a page displaying recent item listings.
            - So that I can easily log out to keep my information secure.

## 1. Collection Items
### Create Collection Items
- As a logged in user, I want to be able to add items to my collection.
    - When I'm on the ```/my-collection``` page:
        - I can search for an item to see if it's release exists in the database already so I can add it to my collection by creating an item of that release.
        - I can add a release to the database if it doesn't exist yet via a modal pop-up, so that I can add an item of that release to my collection without navigating to a new page.
### Viewing Items
- As a logged in or logged out user, I want to be able to view a selection of the most recently added items.
    - When I'm on the ```/``` page:
        - I can view the 20 most recently added items.
            - So that I can see what other users have added to their collections.
- As a logged in or logged out user, I want to be able to view a specific Item or Listing and it's associated Release.
    - When I'm on the ```/items/:id```` page:
            - I can view the details of the Item as well as the associated Release and Listing (if applicable).
                - So that I can choose to view the Release details and Listing details (if applicable) or send a Want to Buy request to the owner with a purchase offer.
### Updating Collection Items
- As a logged in user, I want to be able to edit my Items by clicking an Edit button associated with the Item anywhere that Item appears.
    - When I'm on the ```/```, ```/my-collection```, ```/items/:id``` pages:
        - I can click "Edit" to make permanent changes to the Item I have posted.
            - So that I can fix any errors I make in my item's definition (quality, release, active listing toggle, etc)
### Deleting Collection Items
- As a logged in user, I want to be able to delete my Items by clicking a Delete button associated with the Item anywhere that Item appears.
    - When I'm on the ```/```, ```/my-collection```, ```/items/:id``` pages:
        - I can click "Delete" to permanently delete an Item I have posted.
            - So that I can indicate I know longer have this item in my collection.

## 2. Listings
### Create Listings
- As a logged in user, I want to be able to create a new Listing associated with any Item currently in my collection.
    - When I'm on the ```/``` or ```/my-listings``` page:
        - I should be able to click on the "create-listing" button.
        - I can choose from my items not currently listed and create a listing associated with it.
        - So that I can display which items in my collection are available for purchase.
### Viewing Listings
-  As a logged in or logged out user, I want to be able to view a selection of the most recent created listings.
    - When I'm on the ```/my-listings``` page:
        - I can view my currently active listings.
            - So that I can view any offers, or pending transactions associated with the listing.
### Updating Listings
- As a logged in user, I want to be able to edit my Listings by clicking an Edit button associated with the Listing.
    - When I'm on the ```/my-listings``` or ```/listings/:id``` pages:
        - I can click "Edit" to make permanent changes to the Listings that I have posted.
            - So that I can fix any errors made, or change the asking price of the Listing.
### Deleting Listings
- As a logged in user, I want to be able to delete my Listings by clicking a Delete button associated with the Listing.
    - When I'm on the ```/my-listings``` or ```/listings/:id``` pages:
        - I can click "Delete" to permanently delete a Listing I have posted.
            - So that when I decide the item is no longer for sale, I can easily remove it's Listing.
