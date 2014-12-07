This page will be home to detailed specifications about where the project is going from here. Due to the agile workflows I am using for this project, the specs are a work in progress. This will probably have to be broken down into several smaller wiki pages in the future. These specs will contain information about salient functionality, but may also include details of design and implementation when having such details here will help my workflow.

The attentive reader will notice that this spec document has separate requirements for the presence of links and their functionality. The two are separated to reflect the fact that page design and app development are happening concurrently, so links may be added before the view they point to is developed. Similarly, some specs seem offbeat, or obvious. This is surely the result of some problem we have experienced at some point that necessitated specifying such things.

Lastly, I will point out that specs referring to a collection, or a group or class of elements, will be listed as "specified", rather than "existing", until the listed functionality is fully implemented for the entire group or class.

## General
#### Existing Functionality
* Users should be able to refresh the page at any point and have it return to the view they're on.  

## Login Page
#### Specified Functionality
* The link for password recovery and login help should lead to a help view
* The login form should have a link for users to create an account
* The "create account" link should lead to a view with an account creation form
* The login page should have a link for users to return to the homepage
* The link to return to the homepage should lead to the homepage view.

#### Existing Functionality
* The route for the login form should be /#login
* The login form should have fields for username and password
* The login form should have a link for password recovery and login help
* User should be routed to their dashboard when they log in
* The login page should reroute users to their dashboard if there is session data in the browser already
* The login form should have a "Remember Me" checkbox
* When the "Remember Me" checkbox is checked, the cookies should be stored for a year

## Dashboard
### Side Navigation
#### Specified Functionality
* Search bar should search within app
* Search results should be shown in an attractive view

#### Existing Functionality
* There should be a search bar
* Links to the current view should not cause the page to load again
* Links should point to the given view
* Router should actually navigate to the new view when the link is clicked
* Second- and third-level links should be hidden by default
* Only one link can have second- or third-level links visible at a time
* When a link with multiple levels is clicked, the next immediate level should slide down

### Top Dash Widgets
#### Specified Functionality
* Figures in the dashboard should be drawn from actual model data
* Figures should be updated asynchronously
* Each link should point to the view with more information about that widget's figure

#### Existing Functionality
* There should be 4 widgets at the top of the dashboard with summary figures
* The widgets should be able to be rearranged by dragging and dropping
* Each widget should constitute a link
* Widget text should change colors on hover to match the color of the widget heading

### Task List
#### Specified Functionality
* An algorithm should be implemented to display tasks in the dashboard widget based on status, priority,
  age, and user settings
* Quick-added tasks should appear at the top of the dashboard task list

#### Existing Functionality
* A "quick-add form", consisting of a single input for the title, should appear at the top
  of the list
* The quick-add form should create a task with the given title when the user presses enter
* 10 tasks should be visible on the list widget
* Only the title of the tasks should be visible
* There should be a check-box next to each task to mark it complete
* When the checkbox is checked, the task's status should be changed to complete and it should disappear
  from the list
* When the widget is hovered over, it should display a minimize/maximize icon in the upper right corner
* When the minimize/maximize item is clicked, it should slide toggle the widget
* When an individual task is hovered over, edit/delete icons should appear
* When the delete icon is clicked, the item should be removed from the list and a delete request sent
  to the server
* When the edit icon is clicked, an edit form should appear
* The edit and delete icons should not appear when the form appears
* The edit form should have an update button, which updates the task on the server, and a cancel
  button, which removes the edit form and brings back the task
* The edit form should be pre-filled with existing values of the tasks properties
* The edit form should be populated with the task's existing attributes
* When the title is clicked, the item should expand to display all the task's information
* In the expanded task view, values that are not set for the given task should not be shown
* User should be able to reorder the tasks by dragging and dropping them on the list
* When the tasks are reordered, the new order should be persisted
* Task objects should not be able to be dropped outside the list or extend beyond it
* When the checkbox to the left of the item is clicked, the item should be marked complete;
  a check should appear in the box; a strikethrough should appear through the task's title,
  and it should be removed from the collection after a moment
* When the `backlog` icon is clicked, the task's `backlog` attribute should be set to true
  and it should be removed from the collection.

## Specs to add
* Homepage  
* Dashboard - Main
* Kanban board