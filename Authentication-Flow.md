### Login with Email and Password

1. **Client:** Enter your email and password into the login form.
2. **Client:** On form submit call `$auth.login()` with email and password.
3. **Client:** Send a `POST` request to `/auth/login`.
4. **Server:** Check if email exists, if not - return `401`.
5. **Server:** Check if password is correct, if not - return `401`.
6. **Server:** Create a JSON Web Token and send it back to the client.
7. **Client:** Parse the token and save it to *Local Storage* for subsequent
use after page reload.

### Login with OAuth 1.0

1. **Client:** Open an **empty** popup window via `$auth.authenticate('provider name')`.
2. **Client:** Unlike OAuth 2.0, with OAuth 1.0 you cannot go directly to the authorization 
screen without a valid `request_token`.
3. **Client:** The OAuth 1.0 flow starts with an empty **POST** request to */auth/provider*.
4. **Server:** Respond with a `request_token` parameter.
5. **Client:** Set the URL location of a popup to the `authorizationEndpoint` with a valid `request_token` query parameter, as well as popup options for height and width. This will redirect a user to the authorization screen. After this point, the flow is very similar to OAuth 2.0.
6. **Client:** Sign in with your username and password if necessary, then authorize
the application.
7. **Client:** Send a *POST* request back to the */auth/provider* with 
`oauth_token` and `oauth_verifier` query parameters.
8. **Server:** Do an OAuth-signed `POST` request to the */access_token* URL since we now have `oauth_token` and 
`oauth_verifier` parameters.
10. **Server:** Look up the user by their unique *Provider ID*. If user already 
exists, grab the existing user, otherwise create a new user account.
11. **Server:** Create a JSON Web Token and send it back to the client.
12. **Client:** Parse the token and save it to *Local Storage* for subsequent
use after page reload.