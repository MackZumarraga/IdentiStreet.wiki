# Backend (API) Routes

### `users`

* `POST /api/users` - signs up `user`  

### `listings`

`GET /api/listings` - returns relevant listings (filtered by `data`/`params`  
`GET /api/listings/:id` - returns a particular listing with full information  

### `searches`

`GET /api/searches` - returns relevant `searches `  
`POST /api/searches` - adds a search event  

### `favorited_listings`

`GET /api/:user_id/favorited_listings` - returns a list of `favorited_listings` for the current user  
`POST/ api/favorited_listings` - favorite a listing  
`DELETE /api/favorited_listings` - unfavorite a listing  

### `tracked_searches`
 
`GET /api/:user_id/tracked_searches` - returns a list of `tracked_searches` for the current user  
`POST/ api/tracked_searches` - track a search  
`PATCH/ api/tracked_searches/:id` - update a `tracked_search`  
`DELETE /api/tracked_searches/:id` - delete a `tracked_search`  