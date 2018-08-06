## Components
+ Root
  - App
    + SideNavBar
    + Main Component
    + SongPlayingBar

The following routes, defined in App, will render components between NavBar and SongPlayingBar.
## Routes

* <span style="color:yellow"> * root * </span>
  * Splash
+ /login
  - SessionForm
+ /signup
  - SessionForm
+ /browse/featured
  - FeatureIndex
    + FeatureIndexItem
+ /browse/genres
  - GenreIndex
    + GenreIndexItem
+ /browse/genres/newreleases
  - NewReleaseIndex
    + NewReleaseIndexItem
+ /collection/playlist
  - UserPlaylist Index
    +PlaylistItems
+ /collection/tracks
  - UserSongsIndex
    +UserSongsItems
+ /collection/albums
  - UserAlbumsIndex
    +UserAlbumsItems
+ /collection/artists
  - UserArtistIndex
    +UserArtistItems
+ /search
  - SearchIndex
+ /search/results
  - SearchResultsIndex
    + SearchResultItem
  