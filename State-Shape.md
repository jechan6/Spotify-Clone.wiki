```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jeff_chan"
        img_url: "google.com",
        playlist_ids: [1,2]
      },
      2: {
        id: 2,
        username: "chan"
        img_url: "imgur.com",
        playlist_ids: [1,2]
      }
    },
    songs: {
      1: {
        id: 1,
        title: "In my feelings",
        artist: "drake",
        album_id: 1
      },
      2: {
        id: 2,
        title: "OTW",
        artist: "Khalid"
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Drake's new album",
        artist: "Drake"
      }
    },
    playlist: {
      1: {
        id: 1,
        title: "Drake Jams"
      },
      2: {
        id: 2,
        title: "Feel Good Music"
      }
    },
    playlistsongs: {
      1: {
        id: 1,
        playlist_id: 1,
        song_id: 1
      }
      2: {
        id: 2,
        playlist_id: 1,
        song_id: 2
      }
    },
    followers: {
      1: {
        id: 1,
        playlist_id: 1,
        user_id: 1
      },
      2: {
        id: 2,
        playlist_id: 1,
        user_id: 2
      }
    }
  },
  ui: {
    loading: true/false,
    song-playing: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```
