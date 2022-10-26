```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "yanrivera",
        email: "yanrivera@gmail.com"
      },
      2: {
        id: 2,
        username: "johndoe",
        email: "johndoe@gmail.com"
      },
      3: {
        id: 3,
        username: "cocolopez",
        email: "cocolopez@gmail.com"
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: "App Academy",
        ownerId: 1
      },
      2: {
        id: 2,
        name: "SF Hikers",
        ownerId: 2
      }
    },
    workspaceSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        workspaceId: 1
      },
      2: {
        id: 2,
        userId: 2,
        workspaceId: 1
      },
      3: {
        id: 3,
        userId: 3,
        workspaceId: 1
      },
      4: {
        id: 4,
        userId: 1,
        workspaceId: 2
      },
      5: {
        id: 5,
        userId: 2,
        workspaceId: 2
      }
      6: {
        id: 6,
        userId: 3,
        workspaceId: 2
      }
    },
    messages: {
      1: {
	id: 1,
	authorId: 1,
	content: "We has so much fun yesterday!",
        messageableType: "directMessage",
        messageableId: 1
	},
      2: {
	id: 2,
	authorId: 2,
	content: "Wow!",
        messageableType: "directMessage",
        messageableId: 1
      },
      3: {
        id: 3,
	authorId: 3,
	content: "What's up?",
        messageableType: "channel",
        messageableId: 1
      }
    },
    directMessages: {
      1: {
	id: 1,
	workspaceId: 1
      },
      2: {
	id: 2,
	workspaceId: 1
      }
    },
    directMessageSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        directMessageId: 1
      },
      2: {
        id: 2,
        userId: 2,
        directMessageId: 1
      },
      3: {
        id: 3,
        userId: 1,
        directMessageId: 2
      },
      4: {
        id: 4,
        userId: 2,
        directMessageId: 2
      },
      5: {
        id: 5,
        userId: 3,
        directMessageId: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: "golden-gate-announcements",
        ownerId: 2,
        workspaceId: 1,
        description: "Lectures: https://github.com/appacademy"
      }
    },
    channelSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        channelId: 1
      },
      2: {
        id: 2,
        userId: 2,
        channelId: 1
      },
      3: {
        id: 3,
        userId: 3,
        channelId: 1
      },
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