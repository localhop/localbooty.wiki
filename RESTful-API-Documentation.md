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
Get all of a user's events
```
userID
```

#### "GET:/user/event/favorites"
Get all of a user's favorited events
```
userID
```

#### "GET:/user/by/phonenumber"
Get a user's information from their phone number
```
phoneNumber
```

Groups
=

#### "POST:/user/group/"
Create a new a group for the given user
```
userID
groupName
```

#### "POST:/group/user/"
Add the given user to the given group
```
userID
groupID
```
