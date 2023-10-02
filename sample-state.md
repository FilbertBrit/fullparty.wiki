{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Rebecca Lopez"
      },
      2: {
        id: 2,
        username: "Melissa Gomez"
      }
    },
    events: {
      11: {
        id: 11,
        description: "Farewell party",
        location: "TBD",
        date: "080124",
        authorId: 2
      },
      25: {
        id: 25,
        description: "Birthday party",
        location: "TBD",
        date: "120123",
        authorId: 2
      },
      30: {
        id: 30,
        description: "New Years party",
        location: "TBD",
        date: "123123",
        authorId: 1
      }
    },
    rsvps: {
        1: {
           id: 1, 
           status: 2,
           userId: 1,
           eventId: 11
        },
        2: {
           id: 2, 
           status: 2,
           userId: 2,
           eventId: 30
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Pin is incorrect"],
    eventForm: ["date is invalid, date cannot be in the past."],
  },
  session: { currentUserId: 25 }
}