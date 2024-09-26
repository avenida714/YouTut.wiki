API Routes

# Authentication Routes
Authenticate User (GET /)

    Description: Checks if the user is authenticated by fetching the current session from the backend.
    Frontend Usage: The authenticate() function in Redux dispatches the SET_USER action to store the user in the state.
    Response: Returns the current user's data or an error if unauthorized.

Login (POST /login)

    Description: Logs in a user with email and password.
    Body: { email, password }
    Frontend Usage: The login() function sends a POST request and dispatches the SET_USER action upon success.
    Response: User object or validation errors.

Logout (GET /logout)

    Description: Logs the user out by clearing the session.
    Frontend Usage: The logout() function dispatches the REMOVE_USER action to reset the user state.
    Response: Success message.

Sign Up (POST /signup)

    Description: Creates a new user and logs them in.
    Body: { username, email, password }
    Frontend Usage: The signUp() function sends a POST request and dispatches SET_USER on success.
    Response: New user object or validation errors.

Load User by ID (GET /users/:id)

    Description: Fetches user data by ID.
    Frontend Usage: The loadUserRequest() function dispatches LOAD_USER after a successful fetch.
    Response: User object or error if not found.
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

# User Routes
    Get All Users (GET /users)
        Description: Retrieves a list of all users.
        Response: List of users.
    Get One User (GET /users/<int:id>)
        Description: Retrieves a user by ID.
        Response: User object or error if not found.

# Error Handling

    403 Forbidden: User is unauthorized for the action.
    404 Not Found: Resource does not exist.
    400 Bad Request: Validation errors.

