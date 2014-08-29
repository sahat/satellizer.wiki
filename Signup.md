Here is the workflow for **signup** with **Email** and **Password**:

1. **Client:** Enter your email and password into the signup form.
2. **Client:** On form submit call `$auth.signup()` with email and password.
3. **Client:** Send a `POST` request to `/auth/signup`.
4. **Server:** Create a new user account then return `200 OK`.
5. **Client:** Redirect to `signupRedirect`. (Default: '/login')

**NOTE:** You are not forced to use an **email** you can use a **username** u other thing.