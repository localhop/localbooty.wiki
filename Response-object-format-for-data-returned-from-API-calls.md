The responses sent from the server back to the client when making an api call such as a GET request (ex: /create/user/group/:userid/:group) has the following format

```javascript
{
    text:  // The json query result from mysql,
    error: // The error returned by mysql if the query failed 
}
```

If the query completed successfully, `error` will be set to the empty string. If the query failed, `error` will contain the mysql error and `text` will be set to the empty string.