```
state = {

    session: {
        user: {}
    },

    search: {
        users: {},
        users_list: [{}, {}, {}, ...]
        messages: {},
        channels: {}
    },

    channels: {
        id:  { users: {}, messages: {}, all_messages: [] },
        id:  { users: {}, messages: {}, all_messages: [] },
        ...,
        channel_list: [ {}, {}, {}, ... ],
        dm_list: [ {}, {}, {}, ... ]
    }

}
```

***

## State
```
state: {
    session: {},
    search: {},
    channels: {}
}
```
## Session
```
user: {
    id: Number,
    first_name: "",
    last_name: "",
    email: "",
    password: ""
}
```
## Search
```
--> state.search
search: {
    users: {},
    users_list: [{}, {}, {}, ...]
    messages: {},
    channels: {}
}

--> state.search.users (Object.values to list on nav bar)
users = {
    id: {},
    ...
}

--> state.search.users[id]
users[id] = {
    id: Number,
    first_name: "",
    last_name: "",
    email: "",
}

--> state.search.users_list {
users_list: [
    {}, {}, {}, ...
]
}

--> state.search.messages
// for future implementation of search for messages

--> state.search.channels
// for future implementation of search for channels

```
## Channels
```
--> state.channels
channels: {
    id: {},
    id: {},
    ...,
    channel_list: [],
    dm_list: []
}

--> state.channels[id]
channels[id] = {
    id: Number,
    owner_id: Number,
    title: String,
    is_dm: Boolean,
    description: Text,
    users: {},
    messages: {},
    all_messages: [{}, {}, {}, ...]
}

--> state.channels[id].users
users = {
    {},
    {},
    ...
}

--> state.channels[id].users[id]
users[id] = {
    username: String,
    first_name: String,
    last_name: String,
}

--> state.channels[id].messages
messages = {
    {},
    {},
    ...
}

--> state.channels[id].messages[id]
messages[id] = {
    user_id: Number,
    channel_id: Number,
    content: Text
}

--> state.channels[id].all_messages //to map over in react
all_messages = [
    {
        user_id: Number,
        channel_id: Number,
        content: Text
    },
    ...
]

--> state.channels.channel_list (to list on nav bar)
channel_list: [
    { 
        id: Number,
        owner_id: Number,
        title: "",
        is_dm: False,
        description: "",
        messages: {},
        users: {}
    },
    ...
]

--> state.channels.dm_list (to list on nav bar)
dm_list: [
    { 
        id: Number,
        title: "",
        is_dm: True,
        messages: {},
        users: {}
    },
    ...
]

```