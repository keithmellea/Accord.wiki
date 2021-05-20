# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Users

* A logged in user may edit their own account information.

  Edit: 
   - PUT /users/:id
   - DELETE /users/:id


## Servers
* A logged in user can create a server without a page reload by using the Create Server button which opens a modal.
  
  Create:  
   - POST /servers
   - DELETE /servers/:id

* A logged in user can join a server without a page reload by clicking on the Join Server button under a specific server in the Explore page.
  
  Edit:
  - POST /join_for_users
  - POST /join_for_servers
  - DELETE /join_for_users/:id
  - DELETE /join_for_servers/:id

## Channels

* A logged in admin can create a channel without a page reload by using the Add Channel button.
  
  Create:  
   - POST /channels
   - DELETE /channels/:id

## Chat

* A logged in user belonging to a specific server can send a message in a specific channel without a pagae reload.

  Create:
  - POST /channels/:id/chats

* A logged in user belonging to a specific server can edit or delete messages they've sent in a specific channel without a page reload.
  Edit:
  - POST /channels/:id/chats/:id
  - DELETE / channels/:id/chats/:id

## Tags

* A logged in user may add or remove a tag from a book without causing a refresh/redirect.

  Create: 
   - POST /books/:id/tags

  Delete:
  - DELETE /books/:id/tags/:id