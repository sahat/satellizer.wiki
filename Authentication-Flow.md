## Login with Email and Password

1. **Client:** Enter your email and password into the login form.
2. **Client:** On form submit call `$auth.login()` with email and password.
3. **Client:** Send a `POST` request to `/auth/login`.
4. **Server:** Check if email exists, if not - return `401`.
5. **Server:** Check if password is correct, if not - return `401`.
6. **Server:** Create a JSON Web Token and send it back to the client.
7. **Client:** Parse the token and save it to *Local Storage* for subsequent
use after page reload.