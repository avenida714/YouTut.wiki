API Routes

# Authentication Routes
Authenticate User (GET /)

    Description: Checks if the user is authenticated.
    Response: Returns the current user's data if logged in, otherwise an error.

Login (POST /login)

    Description: Logs in a user with email and password.
    Body: { email, password }
    Response: User object or error message.

Logout (GET /logout)

    Description: Logs the user out.

Sign Up (POST /signup)

    Description: Creates a new user and logs them in.
    Body: { username, email, password }
    Response: New user object or validation error.

# Comment Routes
Edit Comment (PUT /comments/<int:id>)

    Description: Edits a comment if the user is the author.
    Body: { comment }
    Response: Updated comment or authorization error.

Delete Comment (DELETE /comments/<int:id>)

    Description: Deletes a comment if the user is the author.
    Response: Success message or authorization error.


# Tut Routes
Get All Tuts (GET /tuts/all)

    Description: Retrieves all tutorial videos.
    Response: List of tutorials.

Get One Tut (GET /tuts/<int:id>)

    Description: Retrieves a tutorial by ID.
    Response: Tutorial object.

Create Tut (POST /tuts)

    Description: Creates a new tutorial video.
    Body: { tut_title, tut_video, description, thumbnail_pic }
    Response: Created tutorial or validation error.

Delete Tut (DELETE /tuts/<int:id>)

    Description: Deletes a tutorial if the user is the owner.
    Response: Success message or authorization error.

Update Tut (PATCH /tuts/<int:id>/update)

    Description: Updates a tutorial's details.
    Body: { tut_title, tut_description }
    Response: Updated tutorial or validation error.