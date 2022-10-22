```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "yanrivera",
        email: "yanrivera@gmail.com",
        workspacesId: [1],
        messagesId: []
      },
      2: {
        id: 2,
        username: "johndoe",
        email: "johndoe@gmail.com",
        workspacesId: [1],
        messagesId: [1, 2]
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: "App Academy", 
        creatorId: 1,
        usersId: [1, 2],
        channelsId: [1],
        directMessagesId: [1]
      },
      2: {
        id: 2,
        name: "SF Hikers",
        creatorId: 2,
        usersId: [2],
        channelsId: [],
        directMessagesId: []
      }
    },
    messages: {
        1: {
           id: 1, 
           authorId: 2,
           content: "We has so much fun yesterday!",
           directMessagesId: 2,
           groupMessagesId: null,
           channelId: null
        },
        2: {
           id: 2, 
           authorId: 2,
           content: "I love you guys!",
           directMessagesId: null,
           groupMessagesId: 1,
           channelId: null
        }
    },
    directMessages: {
        2: {
           id: 2, 
           authorId: 2,
           workspaceId: 2,
           messagesId: [1],
           usersId: [2, 1]
        }
    },
    groupMessages: {
        1: {
           id: 1, 
           authorId: 1,
           workspaceId: 1,
           messagesId: [1],
           usersId: [2, 1, 3]
        }
    },
    channels: {
        1: {
           id: 1, 
           name: "golden-gate-announcements",
           creatorId: 2,
           workspaceId: 1, 
           description: "Lectures: https://github.com/appacademy",
           messagesId: [5, 7],
           membersId: [2, 1, 3]
        }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```