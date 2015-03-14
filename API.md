### `Session` Service

`Session.create(userID, token)` - creates user session, saves to local (session) storage, saves (updates) user session in our database.  
`Session.destroy()` - destroys current user session.  
`Session.getCurrentUser()` - returns currently authorized user.