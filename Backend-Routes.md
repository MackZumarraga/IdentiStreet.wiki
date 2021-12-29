# Backend (API) Routes



### HTML
* `GET /` `StaticPagesController#root`



### API Endpoints

#### `users`

* `GET /api/users:id` - returns an individual (current) user 
* `POST /api/users` - signs up `user`  

#### `session`

* `POST /api/session` - logs in a `user` - returns home page with the user tab
* `DELETE /api/session` - logs out a 'user' - returns home page without the user tab

#### `listings`

* `GET /api/listings` - returns relevant listings (filtered by `data`/`params`  
* `GET /api/listings/:id` - returns a particular listing with full information  
* `POST /api/listings` - creates a new listing, returns that listing's information  
* `PATCH /api/listings/:id` - edits a particular listing, returns that listing's new information  
* `DELETE /api/listings/:id` - deletes a listing, returns that listing's new information   

#### `searches`

* `GET /api/searches` - returns all `searches`  
* `GET /api/searches/:id` - returns relevant `search`  
* `POST /api/searches` - adds a search event  
* `PATCH/api/searches/:id` - updates a `search`  
* `DELETE/api/searches/:id` - deletes a `search`  

#### `favorited_listings`
 
* `POST/ api/favorited_listings` - favorite a listing  
* `DELETE /api/favorited_listings` - unfavorite a listing  

