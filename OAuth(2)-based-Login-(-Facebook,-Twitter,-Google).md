Hot provides a convenient integration with OAuth/OAuth2 authentication providers like Facebook, Twitter or Google. 

These services allow a user to authenticate using an existant account on social networks like Facebook, twitter or Google+. The services implement the OAuth/OAuth2 open standard for authorisations.

Traditionally integrate these services is complexe and error prone. It involves including a client side Javascript script (specific to each provider) in order to launch the authentication process. Hot makes this process easy. 

The authentication workflow follows these steps:

1. Clicking a link on a webpage from which you want to authenticate. This will redirect you on an authentication form provided by the OAuth provider. 
1. Entering your social account credentials on this form and submit.
1. Come back on the original page with a valid session cookie allowing to access protected static assets and REST services.

## Provider forms links

* Facebook: `/connect/facebook`
* Twitter:  `/connect/twitter`
* Google: `/connect/google`

