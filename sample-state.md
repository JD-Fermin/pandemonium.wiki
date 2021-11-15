# Sample State

```json
{
 entities: {
    users: {
      69: {
        id: 69,
        username: "Pisces",
        email: "pisces@email.com"
      },
      23: {
        id: 23,
        username: "SuperMegaChap",
        email: "tresse@xyx.co"
      },
      14: {
        id: 14,
        username: "UltimateSenpai",
        email: "xyzz@sstr.xyz"
      }
    },
   
    servers: {
      1: {
        id: 1,
        ownerId: 69,
        name: "Euphemisms"
      },
      29: {
        id: 29,
        ownerId: 14,
        name: "CoderZ",
        description: "gathering of the night typers"
      }
    },
    memberships: {
      12: {
        id: 12,
        userId: 23,
        serverId: 14
      },
      34: {
        id: 34,
        userId: 43,
        serverId: 22
      }
    },

    channels: {
      3: {
        id: 3,
        serverId: 45,
        name: "general" 
      },
      37: {
        id: 37,
        serverId: 11,
        name: "deep labs"
      },

   
      10: {
        id: 10,
        serverId: 29,
        name: "general"
      }
    },
    
    messages: {
      43: {
        id: 43,
        authorId: 45,
        content: "ruby or python?"
      },
      48: {
        id: 48,
        authorId: 56,
        content: "heck yes!"
      },

    
      73: {
        id: 73,
        authorId: 56,
        content: "insert gibberish here"
      }
     
    },
    
    channel_messages: {
      33: {
        id: 33,
        messageId: 43,
        serverId: 12
      },
      48: {
        id: 48,
        messageId: 56,
        serverId: 12
      },

    
      73: {
        id: 73,
        messageId: 56,
        serverId: 14
      }
     
    },

    direct_messages: {
      63: {
        id: 63,
        messageId: 35,
        receiverId: 12
      },
      4: {
        id: 4,
        messageId: 56,
        receiverId: 23
      },

    
      7: {
        id: 7,
        messageId: 23,
        receiverId: 12
      }
     
    }
    
  },

 
  ui: {
    loading: false,
    modal: "serverInfo"
  },

 
  session: {
    currentUserId: 78
  },

 
  errors: {
    login: ["Invalid email or password!"],
    signup: ["Username already taken!", "Password too short!"]
  }
}
```