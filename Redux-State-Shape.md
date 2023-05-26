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
 session: {currUser: {id: #, user_name:  'string', display_name: 'string', email: 'string', profile_pic: 'url', bio: 'text'}},
 users: {users: {{id: #, user_name:  'string', display_name: 'string', email: 'string', profile_pic: 'url', bio: 'text'}, ....}},
 servers: {servers: {}, currServer: {}},
 channels: {channels: {}, currChannel: {}}  
}
```

## Clicking on a Server

```
state: {
 session: {},
 users: {},
 servers: {servers: {}, currServer: {}},
 channels: {channels: {}, currChannel: {}} 
}

```

## Clicking on a Channel

```
state: {
 session: {},
 users: {},
 servers: {servers: {}, currServer: {}},
 channels: {channels: {}, currChannel: {}} 
}
```

