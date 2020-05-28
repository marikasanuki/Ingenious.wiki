# HTML     
* GET / StaticPagesController#root


# API Endpoints

## `users`
* POST /api/users - signs up a user

## `session`
* POST /api/session – logs in a user
* DELETE /api/session – logs out a user

## `tracks`
* GET /api/tracks - returns all tracks ("CHARTS" index page)
* GET /api/tracks/:id - returns individual track 

## `annotations`
* POST /api/annotations – user creates an annotation
* PATCH /api/annotations/:id – user updates an annotation
* DELETE /api/annotations/:id – user deletes OWN annotation

## `upvotes`
* POST /api/annotations/:annotation_id/upvotes  – when a user upvotes an annotation
* DELETE /api/annotations/:annotation_id/upvotes – when a user unupvotes an annotation

## `comments`
* POST /api/comments – user creates a comment
* DELETE /api/comments/:id – user deletes OWN comment

