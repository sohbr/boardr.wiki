## Root Component
* Root
  * App
    * NavBar
    * Main Page
    * Footer

## NavBar
* NavBar
  * Components:
    * SessionButtonsContainer
      * SessionButtons
  * State:
    * Session

## Photostream
* PhotostreamContainer + Photostream
  * Components:
    * PhotoThumbnails
  * State:
    * Photos

## Albums
* AlbumsContainer + Albums
  * Components:
    * AlbumsThumbnails
  * State:
    * Albums, Photos

## Photo Show
* PhotoShowContainer + PhotoShow
  * Components:
    * PhotoSingleView
  * State:
    * Photos
* CommentsIndexContainer + CommentsIndex
  * Components:
    * CommentsIndexItem
    * CommentsCreate
  * State:
    * Comments, Photos, Users
* TagsIndexContainer + TagsIndex
  * Components:
    * TagsIndexItem
  * State:
    * Tags, Photos



