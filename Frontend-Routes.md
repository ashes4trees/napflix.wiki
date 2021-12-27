## Organization of Frontend Components:

* Root
    * App
        * NavHeader
            * NavLinks
             * SearchBar
            * CurrentUserAvatar
        * [ Main Component ]

The NavHeader and its child components will not be rendered until a user signs in and selects a profile. The following routes will render the components as the [Main Component] above.

***

## If not logged in:

* `/`
    * `SplashContent`
        * `SignInHeader`
        * `SignUpBar`
* `/signin`
    * `SignInForm`

## If logged in:

    * `/`
        * Redirects to `/browse`
    * `/browse`
        * `FeaturedMovie`
        * `GenreList`
            * `MovieListItem`
    * `/my-list`
        * `MovieListItem` 
    * `/search
        * `MovieListItem`
    * `/watch/:movieId`
        * `VideoControls`
        
## Modals:

* signup
* select profile
* manage profiles