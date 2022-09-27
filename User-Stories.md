# Users

Sign up - As a new visitor to the site, users can create an account using the YouTut sign-up form. Signed out users will NOT be allowed to comment on or create/upload tutorial videos (Tuts). 

Demo - A demo user will be available for those who do not wish to go through the registration process. Signing in with the Demo will allow visitors to use the full function of the site as if they were logged in. 

Log In - Users with an account will be able to log in.

Log Out - Users who are logged in can log out and be directed to the splash page. 

### Acceptance Criteria:
* Page should be attractive
* Log in, Demo, and signup buttons should be easily accessible from the Splash Page.

# Videos (Tuts) -- FULL CRUD


Logged in users, including the Demo user, can clearly see a button that allows them to create an image post.
This button will show them a form to input all information needed: image url (or aws later), and a description. A submit button will successfully create the image post once all fields are filled out properly; validations will ensure that data is legitimate, and an error warning will be displayed when it is not.

Logged in users can also view image posts, comment on posts, and like posts from other users. Users who are not logged in will be unable to engage with posts in this way. 

Logged in users will be able to edit the details of only those posts they have created.

Logged in users will be able to delete image posts that only they have created. 

### Acceptance Criteria:
* A user’s feed will be populated by all tuts.
* Users can click on a Tut in order to view it’s information: stream the video, read description, give likes, and comment.
* The profile page of each user will catalog all of their Tuts. 
* Logged in users can comment on and/or like posts.
* Logged out users will be allowed to watch any Tut, and view any profile, but they will not be allowed to like or comment until they have logged in.
* Edit and delete functions will only be enabled if the user is the owner/creator of the Tut.




# Commenting on Tuts -- FULL CRUD

Logged in users, including the Demo user, can clearly see a comment field that allows them to comment on a Tut video.
A post button will activate when a comment field is no longer empty. This button will successfully allow users to post comments.
All users can read comments posted by themselves and other users. If a user is logged out, they will be redirected to log in when they click in the comment area.

### Acceptance Criteria:
* All Tut posts will have an accompanying text field where comments can be made.
* The text box for comments will redirect to the login page if a user is not logged in; if they are, they will be allowed to type and submit comments.
* The post button will submit the text field and the user will see their comment.
* Comments can be deleted if the user is the owner of the comment.
* Comments can be read by anyone, logged in or out.
* An update button will be visible to only those who own the comment. When pressed, users will be allowed to change the text of their comment and resubmit it.

# Video Player
All users will be able to stream Tuts with a video player. This player will allow users to start, stop, and pause any Tut. The player will also have volume/mute control, as well as a meter to show the completed duration of time. 

### Acceptance Criteria:
* Each Tut can be viewed in a play single Tut page.
* The video player will function to start, stop, and pause video of any Tut.
* The video player will have volume and mute controls.
* The graphical meter will get larger/smaller to reflect the section of the stream.


# Likes 
Logged in users, including the Demo user, can like Tuts by clicking on a like icon. Likewise, another icon for "dislike" will also be available to dislike a Tut. Both like and dislike can be reversed by clicking the icon again, thus deactivating it. All Tuts will show a tally of their likes, but will not display dislikes. This tally will increment by one when a user likes a post; it will decrement by one when the same user decides to unlike a post. A user will not be able to like and dislike a post at the same time; liking a post will untoggle a dislike and vice versa.
Users can only like a post one time; users can only dislike a post one time.

### Acceptance Criteria:
* Likes will only be functional when a user is logged in.
* Tuts will maintain a dynamic tally of their likes.
* A user cannot like/dislike a post more than once.
* Liking a post will reverse a dislike (and vice versa).

# AWS 
All logged in users will have the ability to upload Tut videos through AWS.

### Acceptance Criteria: 
* Upload functionality will only be allowed for logged in users.
* Users will have a page where they can see their uploaded Tuts.
* Users will not be allowed to upload Tuts that are longer than 6 minutes (this is subject to change).




