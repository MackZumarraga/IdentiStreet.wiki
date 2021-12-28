### Organization for Frontend Components:

- Root  
     - App
       - `NavTopBar`
         - `NavLinks`
       - [Main Component]
********

### If not logged in:

- `/login&register`
     - `Login&RegisterHeader`
     - `Login&RegisterForm`
********

### Either:

- `/`
     - `SearchBar`
       - for address or agent
     - `FilterBox`
       - `AdvancedOptionsFilter`
     - `TrendingApartments`
     - `Blogs`
- `/category/location`
     - `ListingsIndex`
       - `ListingsIndexItem`
         - `FavoriteListingButton`
       - `SaveSearch`
       - `MapView`
- `/listing/:id`
     - `PhotoCarousel`
     - `ListingDescription`
     - `FavoriteListingButton`
     - `ScheduleShowingButton`
********

### If logged in:

- `/TrackedSearches`
     - shows a link that redirects to search with applied filters
- `/FavoritedListings`
     - show list of listings current user has favorited
- `/Account`
     - allows user to edit name, email, and phone number
********

### Modals:
- login/register
- tour request
