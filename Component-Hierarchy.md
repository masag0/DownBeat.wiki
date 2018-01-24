# Downbeat Component Hierarchy

## General 

* App
  * TopNav
  * LeftNav
  * RightNav
  * FooterAudioPlayer
  * MainPage

## Session

* SessionFormContainer
  * SessionForm

## Dashboard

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

* TrackListContainer
  * TrackList
    * TrackListItemContainer
      * TrackListItem

## Artist

* AlbumContainer
  * Album
    * TrackListContainer
      * TrackList
        * TrackListItemContainer
          * TrackListItem

## User

* UserContainer
  * User
    * Followers

## Search

* SearchIndexContainer
  * SearchIndex
    * Songs
    * Artists
    * Playlists
    * Profiles

