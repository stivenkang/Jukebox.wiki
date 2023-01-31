```
{
  entities: {
    users: {
      5: {
        id: 5,
        username: "stiven"
      },
      10: {
        id: 10,
        username: "sandy"
      }
    },
    songs: {
      1: {
        id: 1,
        songName: "West Coast Love",
        artistId: 8
      }
    },
    artists: {
      8: {
        id: 8,
        artistName: "Emotional Oranges"
      }
    },
    playlists: {
      1: {
        id: 1,
        currentUserId: 5,
        playlistName: "jamz"
      }
    },
    albums: {
      1: {
        id: 1,
        artistId: 8,
        albumTitle: "The Juice: Vol. II"
      }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    sessionErrors: []
  },
  session: { currentUserId: 5 }
}