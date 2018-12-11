
Our components are organized as follows:
+ `Root`
   + `App`
     + `navBar`
     + `hoopWithStranger`
     + `footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
+ `/login`
   + `SessionForm`
+ `/signup`
   + `SessionForm`
+ `/users/:userId`  ->    user info
   + `profileComponent`
+ `/cities`      ->    shows all cities
   + `citiesIndex`
   + `eventsIndex`
        + `eventsIndexItem`
+ `/events/:eventsId`  ->    shows event
    + `eventsShow`
+ `/events/:eventId/edit` -> edit the event (if user is the admin)
    + `eventsForm`
+ `/events/:eventId/new`
    + `eventsForm`