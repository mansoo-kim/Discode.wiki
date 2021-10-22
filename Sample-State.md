```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "minnie"
      },
      2: {
        id: 2,
        username: "shiro"
      },
      3: {
        id: 3,
        username: "dabi"
      }
    },
    servers: {
      1: {
        id: 1,
        ownerId: 1,
        name: "True Study Buddies Come to FL"
      },
      2: {
        id: 2,
        ownerId: 2,
        name: "One Brain One Cohort"
      }
    },
    channels: {
      1: {
        id: 1,
        serverId: 1,
        name: "general"
      },
      2: {
        id: 2.
        serverId: 2,
        name: "homework help"
      }
    },
    conversations: {
      1: {
        id: 1,
        name: "AAAA"
      },
      2: {
        id: 2,
        name: "dabi, minnie, shiro"
      }
    },
    messages: {
      1: {
        id: 1,
        userId: 1,
        body: "something about weather",
        messageableType: "channel",
        messageableId: "1"
      },
      2: {
        id: 2,
        userId: 1,
        body: "hello homies",
        messageableType: "conversation",
        messageableId: "1"
      }
    }
  },
  errors: {
    createAccount
    login: ["Incorrect username or password."],
    server: ["Server name cannot be blank."]
  },
  ui: {
    loading: false,
    modal: false
  },
  session: {
    currentUserId: 1
  }
}
```