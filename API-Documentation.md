# API Documentation

## Session Endpoints
## User Endpoints

*  `POST /user/signup` - create a new user 
*  `GET /user/:id` - get a specific user by ID 
*  `POST /user/login` - user login 
*  `DELETE /user/logout` - logout specific user by ID PUT /user/edit - edit a user 

## Server Endpoints

* `GET /server/:id` - get all servers 
* `POST /server`- create a new server 
* `PUT /server/:id` - update a specific server by ID
* `DELETE /server/:id` - delete a specific server by ID 

## Channel within Server Endpoints
 
* `GET /channels` - get all channels 
* `POST /channels` - create a new channel 
* `GET /channels/:id` - get a specific channel by ID 
* `PUT /channel/:id` - edit a channel by ID 
* `DELETE /channels/:id` - delete a specific channel by ID 
* `POST /channel/:id/message` - send a message in channel 
* `GET /channel/:id/messages` - get all messages in channel 

## Message Endpoints

* `GET /messages/:userid/my-messages` - get all private server messages that belong to a user by ID 
* `PUT /messages/:id `- update a specific message by ID 
* `DELETE /message/:id` - delete a message by ID

## Messaging via Private Server Endpoints


## Bonus Friends List 

* `GET /user/friends` - get all of the users friends
* `POST /user/add-friend` - user can add a friend from the users in the app
* `DELETE /user/remove/:friendId` - user removes friend from their friends by ID 
	


