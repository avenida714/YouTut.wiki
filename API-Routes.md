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