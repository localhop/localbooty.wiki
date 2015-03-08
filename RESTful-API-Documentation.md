Events
=

#### "POST:/new/event"
Create a new event
```
name
description
location
inviteSetting
start
end
userid
```

#### "GET:/event/users"
Get all users associated with an event
```
eventID
attendStatus
```

Users
=

#### "POST:/user/login"
Try to log a user into the app
```

```

#### "POST:/new/user"
Create a new user
```
email
password
phoneNumber
firstName
lastName
profileImageURL
```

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

