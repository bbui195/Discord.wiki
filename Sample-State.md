```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "banana"
            },
            2: {
                id: 2,
                username: "123"
            }
        },
        servers: {
            3: {
                id: 3,
                name: "Bananas",
                ownerId: 1
            },
            4: {
                id: 4,
                name: "test server",
                ownerId: 2
            }
        },
        channels: {
            1: {
                id: 1,
                name: "testing123",
                serverId: 4
            },
            9: {
                id: 9,
                name: "general",
                serverId: 3
            },
            10: {
                id: 10,
                name: "Fruit Talk",
                serverId: 3
            }
        },
        messages: {
            1: {
                id: 1,
                body: "anyone want a banana?",
                type: "channel",
                typeId: 10,
                senderId: 1
            },
            2: {
                id: 2,
                body: "hi banana",
                type: "user",
                typeId:1,
                senderId: 2
            },
            3: {
                id: 3,
                body: "me",
                type: "channel",
                typeId: 10,
                senderId: 2
            },
            4: {
                id: 4,
                body: "hello 123",
                type: "user",
                typeId: 2,
                senderId: 1
            },
        },
        friends: {
            1: {
                id: 1,
                userAId: 1,
                userBId: 2
            },
            2: {
                id: 1,
                userAId: 2,
                userBId: 1
            }
        }
    },
    session: {
        currentUserId: 123
    },
    errors: {
        session: {
            username: "required",
            password: "invalid"
        }
    },
    ui: {
        creatingServer: true/false,
        creatingChannel: true/false,
        viewingProfile: userId/null,
    }
}
```