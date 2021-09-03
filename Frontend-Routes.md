## Frontend Component Organization 
* Root
  * App 
    * TopNavBar
    * MainContent
    
## When not logged in
* `/`
  * `CreateSession`

## Logged in only
* `/feed/`
  * `ProfilePic`
  * `PostForm`
  * `PostIndex`
     * `PostItem`
* `/post/:PostId`
  * `ShowPost`
  * `CommentIndex

## Logged in or out 
* `/:username/` - profile show component 
  * `AboutComponent`
  * `ActivityIndex`
    * `ActivityItem`
  * `PostIndex`
    * `PostItem`
  * `FollowSuggestions`


### Modules
`PostForm` - available on `/feed/`
`SearchForm' - available when logged in and out
