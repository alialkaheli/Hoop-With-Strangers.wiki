

## `users`
+ `POST /api/users` ->        Sign up

## `session`
+ `POST /api/session`   ->    Sign in
+ `DELETE /api/session/:user_id`  -> logout

## `events`
+ `GET /api/event/:events_id`  ->  get event
+ `POST /api/event`   ->    create an event
+ `PATCH /api/event/:events_id`  ->  update an event
+ `DELETE /api/event/:events_id`  ->  delete an event


## `cities`
+ `GET /api/cities`   ->     shows all cities(SF, NY, LA)

## `reservation`
+ `POST /api/reservation`  ->  adds user to the event
+ `DELETE /api/reservation`  ->  remove user from the event

