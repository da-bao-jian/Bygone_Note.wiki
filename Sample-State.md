``` {
   entities: {
     users: {
       1: {
         id: 1,
         email: 'johndoe@gmail.com',
       },
     },
    notes: {
      111: {
        id: 111,
        conetent: "blahblah",
        title: 'good day',
        notebookId: 11
        tagIds: [10,11,12]
      },
    },
    notebooks: {
      11: {
        id: 11,
        title: "big day",
        userId: 1,
        noteIds: [111, 123]
      },
    },
    tags: {
      10: {
        id: 10,
        name: "things",
        userId: 1
      },
    },
    noteTags: {
      10: {
        id: 10,
        tagId: 10,
        noteId: [111,123] 
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    errorForm: ["corresponding fields cannot be empty"],
  },
  session: { currentUserId: 1 }
}
```