# User-facing routes

## `/user/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`
* `POST /demo-user`

## `/user/logout`
* `POST /logout`

## `/user/sign-up`
### Sign up page
This page displays a sign up form
* `GET /sign-up`
* `POST /sign-up`

## `/`
This page displays the server navbar and a list of all the public servers available to join.
* `GET /`

## `/servers/:id/`
This page displays the server and it's channels.
* `GET /servers/:id/`
* `POST /servers/:id/delete`

## `/channels/:id`
This page displays the channel and it's chat.
* `GET /channels/:id`
* `POST /channels/:id/delete`

## `/servers/`
This page displays all the public servers of the website
* `GET /servers/:id/`