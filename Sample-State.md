```
{
   entities: {
      users: {
         1: {
            id: 1,
            username: "Alec",
            email: "alec.keeler@gmail.com"
         }
         2: {
            id: 2,
            username: "Spencer",
            email: "spencer.fakename@fake.com"
         }
      },
      boards: {
         1: {
            id: 1,
            owner: 1,
            title: "My D&D campaign board!",
            date: 03/17/20 13:00
         }
      },
      images: {
         1: {
            id: 1,
            board: 1,
            title: "Main Character",
            url: "fake_file_path.com",
            caption: "This is the main character!",
            date: 03/17/20 13:15
         }
      }
   },
   session: { currentUserId: 1 },
   errors: {
      login: ["Incorrect username/password combination"]
   }
}