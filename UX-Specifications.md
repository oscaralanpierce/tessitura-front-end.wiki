This page will be home to detailed specifications about where the project is going from here. This will probably have to be broken down into several smaller wiki pages in the future. These specs will contain information about salient functionality, but may also include details of design and implementation when having such details here will help my workflow.

The attentive reader will notice that this spec document has separate requirements for the presence of links and their functionality. The two are separated to reflect the fact that page design and app development are happening concurrently, so links may be added before the view they point to is developed.
## Login Page
### Specified Functionality
* The link for password recovery and login help should lead to a help view
* The login form should have a link for users to create an account
* The "create account" link should lead to a view with an account creation form
* The login page should have a link for users to return to the homepage
* The link to return to the homepage should lead to the homepage view.

### Existing Functionality
* The route for the login form should be /login
* The login form should have fields for username and password
* The login form should have a link for password recovery and login help
* User should be routed to their dashboard when they log in
* The login page should reroute users to their dashboard if there is session data in the browser already

## Specs to add
* Homepage  
* Dashboard - Main
* Kanban board