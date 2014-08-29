Here is the workflow for classic **Email** and **Password** login:

1. **Client:** Enter your email and password into the login form.
2. **Client:** On form submit call `$auth.login()` with email and password.
3. **Client:** Send a `POST` request to `/auth/login`.
4. **Server:** Check if email exists, if not return `401`.
5. **Server:** Check if password is correct, if not return `401`.
5. **Server:** Reply with JSON Web Token.
13. **Client:** Parse the token, extract user information from the
payload and save it to Local Storage for subsequent use after page reload.

**NOTE:** You are not forced to use an **email** you can use a **username** u other thing.