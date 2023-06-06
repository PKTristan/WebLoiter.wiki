# API Documentation

## Session Endpoints

*  `POST /login` - user login

     * ``` 
           {
              "id": 1,
              "username": 'demo_user',
              "display_name": 'Demo User',
              "email": 'demo_user@gmail.com',
              "avi": 'url.img',
              "bio": 'bio'
           } 
        ```

*  `DELETE /logout` - logout specific user by ID
    
    * `
       {
         "message": 'Successfuly deleted.',
         "user_id": 1
       }
     `

*  `POST /signup` - create a new user
 
    * ```
            {
                "id": 1, 
                "user_name": 'demo_user', 
                "email": 'demo_user@gmail.com', 
                "createdAt": "2023-05-24 14:35:30", 
                "updateAt": "2023-05-24 14:35:36" 
            }
      ```

## Server Endpoints

* `GET /servers` - get all servers

   * ```
         {"Servers": [{
                     "id": 1, 
                     "server_name": 'justloiter', 
                     "owner_id": 1, 
                     "type": 'Gaming', 
                     "avatar": 'image.url', 
                     "private": True, 
                     "direct_message": True, 
                     "createdAt": "2023-05-24 14:35:30"
                     }]}
       ```

* `GET /servers/:id` - get a specific server by ID

   * ```
        {
               "id": 1,
               "server_name": 'justloiter',
               "owner_id": 1,
               "type": 'Gaming',
               "private": True,
               "direct_message": True
        }       

     ``` 

* `GET /servers/:id/channels` - get all channels that belong to a server

   * ```
        {"Server": {
                 "id": 1,
                 "server_name": 'justloiter',
                 "owner_id": 1,
                 "type": 'Gaming',
                 "Channels": [
                     {"id": 1, "channel_name": '# general'}  
                   ]
        }}
     ```

* `POST /servers`- create a new server

    * ``` 
        {
                     "id": 2,
                      "server_name": 'justkeepsniping',
                      "owner_id": 1,
                      "type": 'Gaming',
                      "avatar": 'image.url',
                      "server_details": 'this server is mostly for convos about snipers loadouts in 
                      mw2',
                      "private": True,
                      "direct_message": False,
                      "createdAt": "2023-05-24 14:35:30", 
                      "updateAt": "2023-05-24 14:35:36" 
        }

      ```

* `PUT /servers/:id` - update a specific server by ID

   * ``` 
        {
                     "id": 2,
                      "server_name": 'justkeepsnipin',
                      "owner_id": 1,
                      "type": 'Gaming',
                      "avatar": 'image.url',
                      "server_details": 'this server is mostly for convos about snipers loadouts in 
                      mw2',
                      "private": True,
                      "direct_message": False
        }

      ```

* `DELETE /server/:id` - delete a specific server by ID

   * ```
       {
         "message": 'Successfuly deleted.',
         "server_id": 1
       }
     ``` 

## Channel within Server Endpoints

* `POST /channels` - create a new channel

   * ```
         {
                     "id": 2,
                      "channel_name": '# custom-loadouts'
                      "server_id": 2,
                      "createdAt": "2023-05-24 14:35:30", 
                      "updateAt": "2023-05-24 14:35:36" 
         }
     ``` 

* `GET /channels/:id` - get a specific channel by ID
   
   * ```
         {
                   "id": 1,
                   "channel_name": '# general',
                   "server_id": 2
         }
     ```

* `PUT /channels/:id` - edit a channel by ID

   * ```
         {
                   "id": 2,
                   "channel_name": '# share-loadouts',
                   "server_id": 2
         }
     ``` 

* `DELETE /channels/:id` - delete a specific channel by ID
   
   * ```
       {
         "message": 'Successfuly deleted.',
         "channel_id": 1
       }
     ``` 
  
* `POST /channels/:id/messages` - send a message in channel

   * ```
       {
                     "id": 1,
                     "message": 'hey guys whats up! imma hop on in 10 min',
                     "user_id": 1,
                     "channel_id": 2,
                     "createdAt": "2023-05-24 14:35:30", 
                     "updateAt": "2023-05-24 14:35:36" 
       }
     ``` 

* `GET /channels/:id/messages` - get all messages in channel

   * ```
       {"Messages": [
                     {
                     "id": 1,
                     "message": 'hey guys whats up! imma hop on in 10 min',
                     "user_id": 1,
                     "channel_id": 2
                     }
       ]}  
     ``` 
    

## Message Endpoints

* `PUT /messages/:id `- update a specific message by ID

* ```
       {
                     "id": 1,
                     "message": 'hey guys whats up! imma hop on in 15 min',
                     "user_id": 1,
                     "channel_id": 2
       } 
     ``` 
 
* `DELETE /messages/:id` - delete a message by ID

   * ```
       {
         "message": 'Successfuly deleted.'
         "message_id": 1
       }
     ``` 





	


