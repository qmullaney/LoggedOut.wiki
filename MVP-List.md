# MVP List
LoggedOut is a LinkedIn clone that will have basic functionality such as creating users, creating posts, commenting, liking, and viewing profiles. 
***

## 1. User Auth - 2 days
* Entering the root path to LoggedOut will take you to /feed/ if signed in, and the signup page if signed out.
* The core functionality is sign up, sign in, and sign out.
* A demo user will exist in sign in or sign up to introduce users to website faster. 
* The sign up process will have users input their names, an about section, work experience, and schooling. The last three being optional.
* Session errors will render accordingly, and new user errors will keep form filled while displaying error.
* Users must sign in to post, comment, and like.
* Users can search, view posts, comments, and profiles when not signed in. 
## 2. Posting - 2 days
* Signed in users will be able to post, edit posts, and delete posts.
* Signed out users can only view posts.
* Posts will render on a signed in person's `/feed`
## 3. Profiles and Connections - 2 days
* Profiles are viewable to anyone.
* Signed in users can view and edit their own profile.
* Profiles will appear in a sidebar as suggestions for connections.
* Users can connect with other users.
* View own connections and other's connections from profile.
* Connections only render when both users connect with each other.

## Search - 2 days
* Search bar takes in a name and searches database.
* Outputs results in a list of clickable profiles in a module in Nav bar.
* Used by both logged in and logged out users.

## 5. Comments and Likes - 2 day
* Ability to comment and like posts for signed in users.
* Users can unlike posts/comments.
* Users can edit and delete their comments.
* Logged out users can view likes and replies underneath posts.
* Likes are counted for each post and comment in respective component.
## 6. Heroku Hosting - half day
## 7. Production README - half day
