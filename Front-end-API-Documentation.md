This documentation is intended to be very thorough. Every feature of the site will be documented here; however, at this point, the docs are still a work in progress, and being done in no particular order. If you're interested in learning more, please check back soon.

## The Homepage
The homepage is probably the least developed part of the app right now. Currently, the homepage does two things. Informing customers about the service is not one of them. Existing users can log in by clicking the login link in the top right corner of the page (user icon). 

New users can use the registration form to sign up for the service. (One of the top links will link directly to this part of the page, but no such link currently exists.) There is no error handling, no password confirmation, and users are not yet required to accept terms of use. Currently, no mail service is set up.

When a user clicks the login link in the top nav, a login form will appear. If the checkbox labeled "Remember Me" is checked (as is the default), cookies are set to expire in a year. Otherwise, session cookies are set. If you enter bad credentials, nothing happens. When a user logs in successfully, they are taken to their dashboard. If they have selected "Remember Me" (i.e., if session data is stored in their browser), future visits to the base URL will redirect them to their dashboard.

The login form works by submitting a `POST` request to the `/login` endpoint, including a hash of the username and password in the `Authorization` header. If the request fails, a 401 error is returned with a `WWW-Authenticate` header. If the request is successful, information about the logged-in user is returned under the `user` node of a JSON object.

## The Dashboard
The user dashboard consists of a top nav bar and a main dashboard area with widgets alerting users about important information. A side nav menu slides down when the user clicks in the top left corner of the screen.

### Top Nav Bar
In the upper right corner of the screen there are 4 menus, the rightmost menu being the user menu. (The user menu is identified by a user icon as well as the user's first and last name. The other 3 menus are currently placeholders and likely to change.) From the user menu, the user can log out. In the future, the user will also be able to view his or her profile using a link from the same menu.

### Side Nav Bar
The side nav bar is currently filled mainly placeholder elements; however, the dashboard and task links are functional. The links do nothing if you are on the page they link to. Otherwise, they link normally. When there are second- or third-level menus, they are shown or hidden by clicking on the main `li`. Only one item can have second-level menus open at a time. 

The side nav bar is invisible by default. The user can toggle it by clicking on the menu kicon in the top left corner of the screen.

The side nav bar also has a non-functioning search tool.

#### Technical Details
The side nav bar is housed in a partial view called `DashboardSidebarView`, which is rendered when the dashboard is loaded and added as an element to the main `DashboardView`. The dashboard links trigger Backbone routes except when the link leads to the current route. 

### Top Dash Widgets
There are four small widgets at the top of the main dash. Each widget offers a numerical summary of some sort. Three of the widgets are currently placeholders; the left-most one, however, tells the user the number of incomplete tasks they have. It updates asynchronously when a task is added, deleted, or marked complete.

#### Technical Details
The top dash widgets are included in the partial view called `TopDashWidgets`, which is rendered in the dashboard on load.

Each of the four top dash widgets is a `div` of classes `.panel` and `.dash-widget`. Each also has a class of `.panel-primary`, `.panel-green`, `.panel-yellow`, or `.panel-red`, which dictate the color of the panel header, and of the `a` and `span.pull-right` elements inside the panel when the panel is hovered over. The cursor is set to be a pointer when it passes over one of the widgets. Each widget will eventually be treated as a link to the view it summarizes, but that has currently been implemented only for the "Tasks" widget.

### Main Dash Area
The main dash area will contain widgets or panels with relevant information. Currently, the only widget is the task panel widget.The main dash area is stored in a view partial called `dashboard-home`.

#### Widgets - General
Eventually, users will have some control over the placement, sizing, and selection of widgets on their dashboard. For now, widgets can only be opened or closed; they are open by default. All widgets are `div` elements of class `.panel`. The panel headings contain the name of the widget and a [Font Awesome](http://fortawesome.github.io/Font-Awesome/) icon representing it. When the cursor is over the panel, a minus sign appears on the top right corner of the panel header. When the user clicks the minus sign, the panel body slides up. When the panel is closed in this way, the minus sign is exchanged for a plus sign. Clicking the plus sign causes the panel body to expand. Neither the minus sign nor the plus sign will be visible when the cursor is not over the panel.

#### Task List Widget
The task list widget gives a user a list of their first 10 incomplete, non-blocking, and non-backlogged tasks. The panel takes the form of a `ul` with individual `li`s separated by a line. Inside each `li` is a checkbox next to the title of the task. The title is truncated to ensure it fits on one line, adding ' ...' at the end of any abbreviated titles. The full title is included as the `name` attribute of the `li`, ensuring a tooltip will appear when the user hovers over it. Clicking the checkbox automatically marks the task complete and triggers an animation that removes it from the view. 

When the mouse hovers over one of the items on the list, backlog, edit and delete icons appear on the right side of the item. When the backlog icon is clicked, the task's `backlog` property is set to `true` and it is removed from the collection. When the delete icon is clicked, the task is deleted from the database and removed from the view. The edit icon is currently non-operational as I am deciding on a different format for edit forms.

Clicking the task's title expands task details, enabling the user to see its deadline, status, priority, and any description or notes. The item can be closed again by clicking the title a second time.

At the top of the list of tasks is a form with a single input and no label. The user can type a title in the input and press ENTER, whereupon a new task with that title will be added to the top of the list and the view will update. In the future, I plan to have tasks just created from the dashboard be among those shown on the dashboard, but that functionality has not been implemented yet.

Tasks are also now draggable and sortable! Their positions update when the user drags them on the list. The quick-add form is excluded from the draggable list, so it remains fixed at the top.

## The Task View
The main task view consists of a Kanban board with columns (in order from left to right) "Backlog", "New", "In Progress", and "Blocking". Currently, the same views as are in the dashboard task panel also render in the Kanban board, but that may change. Task statuses can be changed by dragging them from one column to the other. Although backlogged tasks still have a `status` attribute, they are shown only in the backlog column.

The main task view shows all the user's incomplete tasks. At a later time, I will hide tasks when the lists get too long, adding "next" buttons to show more of them.