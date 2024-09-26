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

    Description: Fetches all tutorials available on YouTut.
    Frontend Usage: The getAllTutsOnYouTut() thunk dispatches the READ_ALL_TUTS action to store all tuts in Redux.
    Response: List of tutorials.

Get a Tut (GET /tuts/<int:id>)

    Description: Fetches a single tutorial by its ID.
    Frontend Usage: The getOneTutById() thunk dispatches the READ_ONE_TUT action to store the tut in Redux.
    Response: Tutorial object.

Get All Tuts of One User (GET /tuts/user/<int:id>)

    Description: Fetches all tutorials created by a specific user.
    Frontend Usage: The getAllTutsOfOneUser() thunk fetches tutorials based on the user ID.
    Response: List of tutorials.

Create a Tut (POST /tuts/upload-tut)

    Description: Uploads a new tutorial video to the platform (with AWS integration).
    Frontend Usage: The uploadTut() thunk dispatches the CREATE_TUT action to store the newly created tut.
    Body: FormData with { tut_title, tut_video, tut_description, thumbnail_pic }.
    Response: New tut object.

Update a Tut (PATCH /tuts/<int:id>/update)

    Description: Updates the details of an existing tut.
    Frontend Usage: The editTut() thunk dispatches the CREATE_TUT action with the updated tut data.
    Body: FormData with updated fields.
    Response: Updated tut object.

Delete a Tut (DELETE /tuts/<int:id>)

    Description: Deletes a tutorial if the user is the owner.
    Frontend Usage: The deleteTut() thunk dispatches the DELETE_TUT action to remove the tut from Redux.
    Response: Success message or error.

Like a Tut (POST /tuts/<int:id>/tut_likes)

    Description: Likes or unlikes a tutorial.
    Frontend Usage: The likeATut() thunk dispatches the LIKE_TUT action to update the liked status of the tut.
    Response: Updated tut object with the new like status.
# User Routes
Get All Users (GET /users)

    Description: Fetches a list of all users on YouTut.
    Frontend Usage: The Redux store can use a custom thunk (not present in your code yet) to dispatch an action storing all users in the app state.
    Response: List of users.

Get One User (GET /users/<int:id>)

    Description: Fetches a single user by their ID.
    Frontend Usage: The loadUserRequest() thunk dispatches the LOAD_USER action to store the user in Redux.
    Response: User object.

# Error Handling

    403 Forbidden: User is unauthorized for the action.
    404 Not Found: Resource does not exist.
    400 Bad Request: Validation errors.

