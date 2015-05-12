# Oudated 05/11/2015.

1. **Client:** Open a popup window via `$auth.authenticate('provider name')`.
2. **Client:** Unlike OAuth 2.0, you cannot go directly to the authentication 
screen without a valid *request token*.
3. **Client:** The OAuth 1.0 flow starts with the **GET** request to */auth/provider*
inside the popup.
4. **Server:** Check if URL contains `oauth_token` and `oauth_verifier` parameters.
5. **Sever:** Initially it does not, so send an OAuth signed **POST** request to 
the */request_token* URL.
6. **Server:** Redirect to the */authenticate* URL with a valid *request token*.
7. **Client:** Sign in with your username and password if necessary, then authorize
the application.
8. **Client:** Send a *GET* request back to the */auth/provider* with 
`oauth_token` and `oauth_verifier` query string parameters.
9. **Server:** Similar to **Step 4**, but this time send an OAuth signed `POST` 
request to the */access_token* URL since we now have `oauth_token` and 
`oauth_verifier` parameters.
10. **Server:** Look up the user by their unique *Provider ID*. If user already 
exists, grab the existing user, otherwise create a new user account.
11. **Server:** Create a JSON Web Token and send it back to the client.
12. **Client:** Parse the token and save it to *Local Storage* for subsequent
use after page reload.