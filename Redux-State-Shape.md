# Slices of State


## Home Page w/o being Logged In

```
state: {
 session: {},
 users: {},
 servers: {currServer: {}},
 channels: {currChannel: {}} 
}

```

## After Logging In

```
state: {
 session: {currUser: {id: #, user_name:  'string', display_name: 'string', email: 'string', profile_pic: 'url', bio: 'text'}},
 users: {users: {{id: #, user_name:  'string', display_name: 'string', email: 'string', profile_pic: 'url', bio: 'text'}, ....}},
 servers: {currServer: {}},
 channels: {currChannel: {}}  
}
```

## Clicking on a Server

```
state: {
 session: {},
 users: {},
 servers: {currServer: {}},
 channels: {currChannel: {}} 
}

```

## Clicking on a Channel

```
state: {
 session: {},
 users: {},
 servers: {currServer: {}},
 channels: {currChannel: {}} 
}

```

## 