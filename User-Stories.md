# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying all products.
      * So that I can easily log out to keep my information secure.

## Photos

* As an unregistered or registered user I want to be able to see a gallery type view of photos posted by other users.
* As a registered user I want to see a gallery type view of photos posted by other users and myself. 
    * As an unregistered or registered user, after clicking on a photo from the `/home` page I want to be taken to the `/:photoId` page where I can see details of a specific photo, such as its upload date, camera info, description, location, and uploader information so I can learn more about how and where the photo was taken. 

* As a logged in user, I want to be able to add photos while on any page by clicking an upload button
    * After uploading I would like to be taken to the detail page of the newly created photo
* As a logged in user I want to be able to update my photo details or delete my photo from the photo detail page `/:photoId`
    * I would like to remain on the photo detail page after editing my photo with the changes visible
    * I would like to be redirected to my profile page with a view of all my photos after deleting, with the 
      deleted photo not visible

## Galleries

* As a registered user, I want to be able to create a gallery to add photos of my choosing from my profile page. 
    * Once my gallery is created I want to remain on my profile page `/:profileId` and see the new gallery appear under the 
      galleries tab
* As an unregistered user, I want to be able to view the galleries of other users from their profile pages or the gallery `/galleries` page. 
* As a registered user, I want to be able to add/remove photos from my gallery (my own photos or the photos of other users).
    * Once I submit my changes I want to remain on my gallery page `:galleryId` and see the changes made
* I want to be able to delete a gallery from my profile page which will not delete the photos inside the gallery. 
    * Once deleted I want to be taken to my profile page to see all my galleries with the deleted one removed

## Comments

* As a logged in user, I want to be able to see reviews and comments left by other users on my photos to get feedback.
* As a logged in user, I want to be able to leave my own comment about another user's photo so that I can share my thoughts with others and interact with other users.
    * When I post my comment I want to see it appear below the other comments on the user's photo detail page `/:photoId`
* As a logged in user, I want to be able to update or delete my own comments about another user's photo. I want to be able to delete unwanted comments posted on my own photos. 
    * I want to remain on the single photo page `/:photoId` after adding, updating, or deleting my comment.

## Likes

* As a logged in or unregistered user, from my photo detail page `/:photoId`, I want to be able to see the number/names of the users who have liked the image
* As a logged in user I want to see a page of all the photos I have liked `/likes`. I want to be directed to this page from a button in the user dropdown menu
* As a logged in user, I want to be able to add or remove a like from another user's image 
    * When I like a photo it will be added to my `likes` page. When I unlike a photo it will be removed from 
      my `likes` page
    * When I like a photo, I should remain on the photo detail page and see my like appear and the number of 
      likes go up by one 

## Search

* I want to be able to create a search for photos by keyword so that I can easily view photos I am interested in.
* After I type in a search and hit enter, I want to be directed to the `/search` page where I will see my results

## Follows

* I want to be able to follow and unfollow other users.
* I want other users to have the option to follow and unfollow me.
* From my `/:profileId` page, I want to be able to open a modal to view a list of my followers/following

## Profile

* I want to be able to create a profile on login that displays information about myself and my photography. 
* As a registered user, I want to be able to edit my profile to update my information.
    * After editing my profile, I want to remain on my profile page with the changes visible `/:profileId`
* As an unregistered user, I want to be able to view the profiles of other users.
* As a registered user, I want to view my profile and the profiles of other users. 
