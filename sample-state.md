```javascript
{
  entities: {
    songs: {
      30: {
        id: 30,
        title: "Nice For What",
        artistId: 11,
        albumId: 37
      },
      29: {
        id: 29,
        title: "Came to my Rescue",
        artistId: 13,
        albumId: 2
      }
    },
    playlists: {
      22: {
        id: 22,
        name: "Chilling by the fire",
        authorId: 10,
        songIds: [...],
        private: true,
      },
      4: {
        id: 4,
        name: "Chilling at church",
        authorId: 9,
        songIds: [...],
        private: false,
      }
    },
    albums: {
      12: {
        id: 12,
        title: "Coloring Book",
        artistId: 7,
        songIds: [...],
        year: 2015
      },
      14: {
        id: 14,
        title: "Drive Slow",
        artistId: 1,
        songIds: [...],
        year: 2017
      },
    },
    users: {
      9: {
        id: 9,
        username: "chanu",
        preferredName: "Chanu",
        likedSongIds: [...],
        likedAlbumIds: [...],
        likedPlaylistsIds: [...],
        likedArtistIds: [...]
      },
      10: {
        id: 10,
        username: "choi",
        preferredName: "Choi",
        likedSongIds: [...],
        likedAlbumIds: [...],
        likedPlaylistsIds: [...],
        likedArtistIds: [...]
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Mac Ayres",
        albumIds: [...],
        songIds: [...],
        bio: "singer"
      },
      7: {
        id: 7,
        name: "Chance the Rapper",
        albumIds: [...],
        songIds: [...],
        bio: "rapper"
      },
    }
  },
  ui: {
    loading: true/false,
    listening: true/false
  },
  errors: {
    login: ["Incorrect login credentials"],
    searchBar: ["The entity you are looking for cannot be found"],
  },
  session: { currentUserId: 10 }
} 
```