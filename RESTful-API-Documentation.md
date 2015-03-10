Base format for API routes:

### http:// web.server.url /class/[(action|how)/][property]

* `class` describes what you are accessing (e.g. user, event, group)
* `action` describes what you are doing with the class (e.g. add, delete, update)
* `how` describes how you get access the class's property (e.g. from, by) and is mostly for human readability
* `property` is the property you wish to access (e.g users, groups, phonenumber, email)

**See full descriptions below** 
 
Events
=

#### "POST:/event/add"
| Description                             | Return value                     | Parameters
| :---------------------------------------| :--------------------------------| :--------- 
|  Creates a new event                    | If the event was successfully created, response.text will contain the number of affected rows in the database, which should always be 1. Else response.error will contain the json formatted MySQL error.| <ul><li>name</li><li>description</li><li>location</li><li>inviteSetting</li><li>start</li><li>end</li><li>userID</li></ul> | 

#### "GET:/event/users"
| Description                             | Return value                     | Parameters
| :-------------------------------------- | :--------------------------------| :--------- 
|  Get all users associated with an event | response.text will be an array containing the list of all users involved with the event with a matching attendStatus (possibly the empty array)| <ul><li>eventID</li><li>attendStatus</li></ul> | 

Users
=

#### "POST:/user/login"
| Description                      | Return value                     | Parameters
| :--------------------------------| :--------------------------------| :--------- 
| Tries to log a user into the app | If a user with the correct information was found, response.text will contain the users information: id, email, phone_number, name_first, name_last, profile_image_url. Else, response.text will be an empty array| <ul><li>phoneNumber</li><li>password</li></ul> | 

#### "POST:/user/add"
| Description                      | Return value                     | Parameters
| :--------------------------------| :--------------------------------| :--------- 
| Create a new user                | If a user with the correct information was found, response.text will contain the users information: id, email, phone_number, name_first, name_last, profile_image_url. Else, response.text will be an empty array| <ul><li>email</li><li>password</li><li>phoneNumber</li><li>firstName</li><li>lastName</li><li>profileImageURL</li>
</ul>

#### "GET:/user/events"
| Description                | Return value                     | Parameters
| :--------------------------| :--------------------------------| :--------- 
| Get all of a user's events | On success, response.text contains a list of the user's event ids.  Else response.text will be an empty array.| <ul><li>userID</li></ul>

#### "GET:/user/event/favorites"
| Description                          | Return value                     | Parameters
| :------------------------------------| :--------------------------------| :--------- 
| Get all of a user's favorited events | On success, response.text contains a list of the user's favorite event ids.  Else response.text will be an empty array.| <ul><li>userID</li></ul>

#### "GET:/user/from/phonenumber"
| Description                          | Return value                     | Parameters
| :------------------------------------| :--------------------------------| :--------- 
| Get a user from their phonenumber    | On success, response.text contains the same information retrieved when logging a user into the app. | <ul><li>phoneNumber</li></ul>

#### "POST:/user/add/group"
| Description                                            | Return value                     | Parameters
| :------------------------------------------------------| :--------------------------------| :--------- 
| Create a group with the specified user as the owner    | On success, response.text contains the number of rows edited in the database (should always be one). | <ul><li>userID</li><li>group</li></ul>

#### "GET:/user/groups"
| Description                                            | Return value                     | Parameters
| :------------------------------------------------------| :--------------------------------| :--------- 
| Get the ids of all groups the user belongs to          | On success, response.text is an array containing the ids of all returned groups. Else, it is an empty array. | <ul><li>userID</li></ul>

Groups
=

#### "POST:/group/add/user/"
| Description                           | Return value                     | Parameters
| :-------------------------------------| :--------------------------------| :--------- 
| Add the given user to the given group | On success, response.text is an integer representing the number of rows affected in the database. Else, response.error contains the error. | <ul><li>userID</li><li>groupID</li></ul>

#### "GET:/group/users"
| Description                           | Return value                     | Parameters
| :-------------------------------------| :--------------------------------| :--------- 
| Add the given user to the given group | On success, response.text is an array containing the user ids of the users in the group. Else, response.error contains the error. | <ul><li>groupID</li></ul>