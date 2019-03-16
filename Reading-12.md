+ OAuth

- Similar to the authorization and authentication that we have been using.

- Primary difference is that in basic authentication we are creating and using tokens native to our app. The process of signing up and signing in is both accomplished through directly sending information in a request to the API and using the response body. In OAuth, this process is managed via a third party, such as Google, Facebook, etc.

- The way it works is we register our apps via the provider, and get a "secret" or token that is unique to our app. This allows our app to make requests to validate a user. For example, if we are using Google, when a user clicks on the icon, Google will verify that our token is correct, and allow our app to receive a response validating the user.