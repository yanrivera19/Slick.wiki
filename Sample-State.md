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
        ownerId: 1,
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
        }
      },
      2: {
        id: 2,
        name: "SF Hikers",
        ownerId: 2,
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
        }
      }
    },
    messages: {
			1: {
				id: 1,
				authorId: 1,
				content: "We has so much fun yesterday!"
			},
			2: {
				id: 2,
				authorId: 2,
				content: "Wow!"
			},
			3: {
				id: 3,
				authorId: 3,
				content: "What's up?"
			}
    },
    directMessages: {
			1: {
				id: 1,
				authorId: 1,
				workspaceId: 1,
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
					}
				},
				messages: {
					1: {
						id: 1,
						authorId: 1,
						content: "We has so much fun yesterday!"
					}
				}
			}
    },
    groupMessages: {
			1: {
				id: 1,
				authorId: 1,
				workspaceId: 1,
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
				messages: {
					2: {
						id: 2,
						authorId: 2,
						content: "Wow!"
					},
				}
    },
    channels: {
			1: {
				id: 1,
				name: "golden-gate-announcements",
				ownerId: 2,
				workspaceId: 1,
				description: "Lectures: https://github.com/appacademy",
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
				messages: {
					3: {
						id: 3,
						authorId: 3,
						content: "What's up?"
					}
				}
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