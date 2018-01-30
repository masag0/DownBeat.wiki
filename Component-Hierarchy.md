# Downbeat Component Hierarchy

## General 

* App
  * TopNav
  * LeftNav
  * RightNav
  * FooterAudioPlayer
  * MainPage 
    Depends on route:
    * Browse
      * Category Nav
      * Featured Scroll
      * Genres And Moods
    * User
    * Search Index
    * Playlist
    * Album
    * Artist

## Splash

* LoginFormContainer
  * LoginForm
* SignupFormContainer
  * SignupForm
* Splash

## Browse

* CategoryNav
* FeaturedScrollContainer
  * FeaturedScroll
* GenresAndMoodsContainer
  * GenresAndMoods

## Genre

* PopularPlaylistsContainer
  * PopularPlaylists
    * PlaylistContainer
      * Playlist

## Playlist

* SongListContainer
  * SongList
    * SongContainer
      * SongItem

## Artist

* AlbumContainer
  * Album
    * SongListContainer
      * SongList
        * SongContainer
          * Song

## User

* UserContainer
  * User
    * FriendContainer
      * Friend

## Search

* SearchIndexContainer
  * SearchIndex
    * Songs
    * Artists
    * Albums
    * Playlists
    * Profiles

## Playlist Form

* PlaylistFormContainer
  * PlaylistForm