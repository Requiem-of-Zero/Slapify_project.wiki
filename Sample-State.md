``` js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Hero",
        email: "hero@hero.com"
      },
      2: {
        id: 2,
        username: "Villian",
        email: 'villian@villian.com'
      }
    },
    likes: {
      1: {
        id: 1,
        like_id: 1
      }
      2: {
        id: 2,
        like_id: 2
      }
    }
    songs: {
      1: {
        id: 1,
        albumId: 1,
        playlistId: 2,
        songName: "The Victim",
        artistName: "Red",
        duration: document.getElementById("theVictim").duration//?
      },
      2: {
        id: 2,
        albumId: 2,
        playlistId: 1,
        songName: "Pain",
        artistName: "Three Days Grace",
        duration: document.getElementById("pain").duration //?
      }
    },
    albums: {
      1: {
        id: 1,
        albumName: "Declaration",
        year: 2020,
        artistName: "Red",
        artistId: 1
      },
      2: {
        id: 2,
        albumName: "One-X",
        year: 2006,
        artistName: "Three Days Grace",
        artistId: 2
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "Slaps",
        userId: [1]
      },
      2: {
        id: 2,
        title: "Hero's friend's playlist",
        userId: [1,2]
      }
    },
    errors: {
      login: ["Invalid credentials"],
      playlistForm: ["Title cannot be blank"]
    },
    ui: {
      playing: true/false,
      modal: true/false
    },
    session: { currentUserId: 1 }
  }
}
```