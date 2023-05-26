# Slices of State


## Home Page w/o being Logged In

```
state: {
 session: {},
 users: {},
 servers: {servers: {}, currServer: {}},
 channels: {channels: {}, currChannel: {}} 
}

```

## After Logging In

```
state: {
 session: {currUser: {id, user_name, display_name, email, profile_pic, bio}},
 users: {users: {{id, user_name, display_name, email, profile_pic, bio}, ....}},
 servers: {servers: {{id, server_name, owner_id, type, avatar, server_details, private, direct_message}, ....}, currServer: {id, server_name, owner_id, type, avatar, private, direct_message}},
 channels: {channels: {{id, channel_name, server_id}, ....}, currChannel: {}}  
}
```

## Clicking on a Server

```
state: {
 session: {currUser: {id, user_name, display_name, email, profile_pic, bio}},
 users: {users: {{id, user_name, display_name, email, profile_pic, bio}, ....}},
 servers: {servers: {{id, server_name, owner_id, type, avatar, server_details, private, direct_message}, ....}, currServer: {id, server_name, owner_id, type, avatar, private, direct_message}},
 channels: {channels: {{id, channel_name, server_id}, ....}, currChannel: {id, channel_name, server_id}, (will load into the first channel in the server)}  
}

```

## Clicking on a Channel

```
state: {
 session: {currUser: {id, user_name, display_name, email, profile_pic, bio}},
 users: {users: {{id, user_name, display_name, email, profile_pic, bio}, ....}},
 servers: {servers: {{id, server_name, owner_id, type, avatar, server_details, private, direct_message}, ....}, currServer: {id, server_name, owner_id, type, avatar, private, direct_message}},
 channels: {channels: {{id, channel_name, server_id}, ....}, currChannel: {id, channel_name, server_id}, (will load into channel that was clicked on)}  
}
```

