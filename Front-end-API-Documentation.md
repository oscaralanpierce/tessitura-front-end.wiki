This documentation is intended to be very thorough. Every feature of the site will be documented here; however, at this point, the docs are still a work in progress, and being done in no particular order. If you're interested in learning more, please check back soon.

## The Homepage
The homepage is probably the least developed part of the app right now. Currently, the homepage does two things. Informing customers about the service is not one of them. Existing users can log in by clicking the login link in the top right corner of the page (user icon). 

New users can use the registration form to sign up for the service. (One of the top links will link directly to this part of the page, but no such link currently exists.) There is no error handling, no password confirmation, and users are not yet required to accept terms of use. Currently, no mail service is set up.

## The Login Page
The login page is pretty no-nonsense. There is a form to enter your credentials, and a button to log in. If the Remember Me checkbox is checked (which is the default), cookies are set to expire in a year. Otherwise, session cookies are set. If you don't have an account, there is currently no link to get one. If you enter bad credentials, the form is cleared and errors appear in the JavaScript console; however, no message is given to the user at this point.

When a user logs in successfully, they are taken to their dashboard. If they have selected "Remember Me", future visits to the mainpage or login page will redirect them to their dashboard unless they log out first.

### Technical Details
The login form works by submitting a POST request to the /login endpoint, including a hash of the username and password in the Authorization header. If the request fails, a 401 error is returned with a WWW-Authenticate header. If the request is successful, information about the logged-in user is returned under the `user` node of a JSON object.

## The Dashboard
The user dashboard consists of top and side nav bars and a main dashboard area with widgets alerting users about important information.

### Top Nav Bar
In the upper right corner of the screen there are 4 menus, the rightmost menu being the user menu. (The user menu is identified by a user icon as well as the user's first and last name. The other 3 menus are currently placeholders and likely to change.) From the user menu, the user can log out. In the future, the user will also be able to view his or her profile using a link from the same menu.

#### Issues
The four menus accessible via the top nav bar are expected to work as follows. When a user clicks on one of the icons, the corresponding menu should appear, and the nav bar element should remain in focus whilst the menu is visible, regardless of mouse positioning. A click anywhere outside the menu, including on the same nav bar element, should cause the menu to close. This functionality is currently not working reliably. Although the menus consistently close as expected, they do not always open when the icons are clicked. Observations have indicated it is often necessary to click somewhere in the `#page-wrapper` area before clicking the icon. The menus are guaranteed not to appear if the user has refreshed the page since logging in.

### Side Nav Bar
The side nav bar is currently filled mainly placeholder elements; however, the dashboard and task links are functional. The links do nothing if you are on the page they link to. Otherwise, they link normally. When there are second- or third-level menus, they are shown or hidden by clicking on the main `li`. Only one item can have second-level menus open at a time. 

The side nav bar also has a non-functioning search tool.

#### Technical Details
The side nav bar is housed in a partial view called `DashboardSidebarView`, which is rendered when the dashboard is loaded and added as an element to the main `DashboardView`. The dashboard links trigger Backbone routes except when the link leads to the current route. 

### Top Dash Widgets
There are four small widgets at the top of the main dash. Each widget offers a numerical summary of some sort. Three of the widgets are currently placeholders; the left-most one, however, tells the user the number of incomplete tasks they have. It updates asynchronously when a task is added, deleted, or marked complete.

#### Technical Details
The top dash widgets are included in the partial view called `TopDashWidgets`, which is rendered in the dashboard on load.

Each of the four top dash widgets is a `div` of classes `.panel` and `.dash-widget`. Each also has a class of `.panel-primary`, `.panel-blue`, `.panel-yellow`, or `.panel-red`, which dictate the color of the panel header, and of the `a` and `span.pull-right` elements inside the panel when the panel is hovered over. The cursor is set to be a pointer when it passes over one of the widgets. Each widget will eventually be treated as a link to the view it summarizes, but that has not been implemented yet.

### Main Dash Area
The main dash area will contain widgets or panels with relevant information. Currently, the only widget is the task panel widget.The main dash area is stored in a view partial called `dashboard-home`.

#### Widgets - General
Eventually, users will have some control over the placement, sizing, and selection of widgets on their dashboard. For now, widgets can only be opened or closed; they are open by default. All widgets are `div` elements of class `.panel`. The panel headings contain the name of the widget and a [Font Awesome](http://fortawesome.github.io/Font-Awesome/) icon representing it. When the cursor is over the panel, a minus sign appears on the top right corner of the panel header. When the user clicks the minus sign, the panel body slides up. When the panel is closed in this way, the minus sign is exchanged for a plus sign. Clicking the plus sign causes the panel body to expand. Neither the minus sign nor the plus sign will be visible when the cursor is not over the panel.

#### Task List Widget
The task list widget gives a user a summary of 10 of their incomplete, non-blocking, and non-backlogged tasks. Currently, the tasks shown are the oldest 10, but I am in the process of writing an algorithm to determine intelligently which tasks should be shown. The panel takes the form of a `ul` with individual `li`s separated by a line. Inside each `li` is a checkbox next to the title of the task. The title is truncated to 60 characters, adding ' ...' at the end of any abbreviated titles. Clicking the checkbox automatically marks the task complete and removes it from the view. 

When the mouse hovers over one of the items on the list, backlog, edit and delete icons appear on the right side of the item. When the backlog icon is clicked, the task's `backlog` property is set to `true` and it is removed from the collection. When the delete icon is clicked, the task is deleted from the database and removed from the view.

Clicking the task's title expands task details, enabling the user to see its deadline, status, priority, and any description or notes. The item can be closed again by clicking the title a second time.

Clicking the edit icon causes an edit form to appear. The edit form has fields for each task attribute, with the current values for that task as placeholders. When the form is submitted, the changes are sent to the server and the display is updated. Currently, no message is displayed if the task is invalid or the request fails.

At the top of the list of tasks is a form with a single input and no label. The user can type a title in the input and press ENTER, whereupon a new task with that title will be added to the list and the view will update. In the future, I plan to have tasks just created from the dashboard be among those shown on the dashboard, but that functionality has not been implemented yet.

Tasks are also now draggable and sortable! Their positions update when the user drags them on the list. As of today, the quick-add form is excluded from the draggable list, so it remains fixed at the top.

##### Issues
The draggable/sortable feature is not without issues, either on the dashboard view or the Kanban board. In particular, the following issues have come up:
* Tasks expanding outside their li's when the title is clicked
* Tasks failing to expand when the title is clicked after they have been moved
* Update forms failing to close after submission
* Problems with text/object spacing inside the li - e.g., things not reliably staying centered

## The Task View
The main task view consists of a Kanban board with columns (in order from left to right) "Backlog", "New", "In Progress", and "Blocking". Currently, the same views as are in the dashboard task panel also render in the Kanban board, but that may change. Task statuses can be changed by dragging them from one column to the other. Although backlogged tasks still have a `status` attribute, they are shown only in the backlog column.