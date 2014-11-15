This documentation is intended to be very thorough. Every feature of the site will be documented here; however, at this point, the docs are still a work in progress, and being done in no particular order. If you're interested in learning more, please check back soon.

## The Homepage
The homepage is probably the least developed part of the app right now. The only functionality in place on the homepage is the link to the login page, accessible through the link (user icon) in the upper right-hand corner.
It is worth noting that **functionality to create a new user has not yet been implemented.**

## The Login Page
The login page is pretty no-nonsense. There is a form to enter your credentials, and a button to log in. There is no way to recover lost credentials, nor is the 'Remember Me' checkbox functional. If you don't have an account, there is currently no way to get one; however if you're me, then you can log in using your credentials. If you enter non-existent credentials, nothing happens to the form, but errors do appear in the JavaScript console.

### Technical Details
The login form works by submitting a POST request to the /login endpoint, including a hash of the username and password in the Authorization header. If the request fails, a 401 error is returned with a WWW-Authenticate header. If the request is successful, information about the logged-in user is returned under the `user` node of a JSON object.

## The Dashboard
Coming soon