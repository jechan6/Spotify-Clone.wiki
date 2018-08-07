```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Jeffrey Chan"
        username: "jeff_chan"
        img_url: "google.com",
        playlist_ids: [1,2],
        favorite_albums: [1,2],
        favorite_artists: [1]
      },
      2: {
        id: 2,
        name: "Jeff Chan"
        username: "chan"
        img_url: "imgur.com",
        playlist_ids: [1,2],
        favorite_albums: [],
        favorite_artists: [1]
      }
    },
    songs: {
      1: {
        id: 1,
        title: "In my feelings",
        artist: "drake",
        features: [1,2],
        song_url: 'google.com'
        album_id: 1
      },
      2: {
        id: 2,
        title: "OTW",
        features: "",
        artist: "Khalid",
        features: [],
        song_url: 'google.com'
        album_id: 1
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
        title: "Drake Jams",
        creator: "Jeffrey Chan",
        song_ids: [1,2,3],
        followers: [1,2]
      },
      2: {
        id: 2,
        title: "Feel Good Music",
        creator: "Bob Smith",
        song_ids: [1,2,3],
        followers: [1,2]
      }
    },
    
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
