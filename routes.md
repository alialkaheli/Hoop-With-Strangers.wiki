
## Backend Routes

## `users`
+ `post`     /api/users ->        Sign up
+ `post`     /api/session   ->    Sign in
+ `delete`   /api/session/:id  -> logout

## `events`
+ `get`      /api/event/:id  ->  get event
+ `post`     /api/event    ->    create an event
+ `patch`    /api/event/:id  ->  update an event
+ `delete`   /api/event/:id  ->  delete an event


## `cities`
+ get       /api/cities   ->     shows all cities(SF, NY, LA)

## `reservation
+ post     /api/reservation  ->  adds user to the event
+ delete   /api/reservation  ->  remove user from the event


## Frontend Routes

+ /login
+ /signup
+ /users/:id   ->    user info
+ /cities      ->    shows all cities
+ /events/:id  ->    shows event
+ /event/:id/edit -> edit the event (if user is the admin)