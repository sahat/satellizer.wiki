1. **Client:** Enter your email and password into the signup form.
2. **Client:** On form submit call `$auth.signup()`, passing an object with email
and password.
3. **Client:** Send a `POST` request to the */auth/signup*.
4. **Server:** Create a new user account then reply with `200 OK`.
5. **Client:** Redirect to the `signupRedirect` route. *Default: `/login`*.