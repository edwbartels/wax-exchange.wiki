# Database Schema and Backend Routes
## Database Schema
![image](https://github.com/user-attachments/assets/eb202308-3509-4b7c-af16-f2e3759e3c60)

## Backend Routes

### Auth

GET /api/session
- Returns (200) current user if authenticated, else returns (401) None

GET /api/track_data/{artist}/{album}
- Returns (200) album art and track data from last.fm public api, else (422)

POST /api/login
- Returns (200) user object and access_token, else (422)

POST /api/logout
- Returns (200) user logged out

POST /api/singup
- Returns (200) user object and access_token, else (422)

POST /api/refresh-token
- Returns (200) refresh token

### Session

GET /api/collection
- Returns (200) current user's collection (set)

GET /api/watchlist
- Returns (200) current user's watchlist (set)

POST /api/watchlist
- Returns (200) item_id: int, else (422)

POST /api/checkout
- Returns (200) order object, else (422)

DELETE /api/watchlist
- Returns (200) item_id: int, else (422)

GET /api/users/
- Returns the information for all users

GET /api/users/:id

 - Returns the information for one user

### Session

GET /api/auth/
- Returns the information for the logged in user

POST /api/auth/signup
- Signs a new user up

POST /api/auth/login
- Logs in a user

DELETE /api/auth/
- Logs out a user

### Items
GET /api/items/
- Returns the information for all items

GET /api/items/:id
- Returns the information for an item

POST /api/items/
- Creates a new item

PUT /api/items/:id
- Updates an item

DELETE /api/items/:id
- Deletes an item

### Listings

GET /api/listings/
- Returns the information for all listings

GET /api/listings/:id
- Returns the information for a listing

POST /api/listings/
- Creates a new listing

PUT /api/listings/:id
- Updates a listing

DELETE /api/listings/:id
- Deletes a listing

### Transactions
GET /api/transactions/
- Returns information on all transactions (data contained here will be limited if not belonging to the current user)

GET /api/transactions/:id
- Returns information on a transaction (limited data if not belonging to current user)

POST /api/transactions
- Creates a new transaction (must be associated to an existing listing associated with the current user)

### Reviews
GET /api/reviews/
- Returns information on all reviews

GET /api/reviews/:id
- Returns information on a review

POST /api/reviews/
- Create a review associated to a transaction. (User must be the buyer or seller to review)

DELETE /api/reviews/:id
- Delete a review

## Bonus Models/Routes to make the site more cohesive and structured
### Artists
GET /api/artists/
- Returns information on all artists

GET /api/artists/:id
- Returns information on an artist

POST /api/artists/
-Create an artist

PUT/DELETE /api/artist/:id
- Edit or Delete an artist (debating whether to include this without some sort of community voting system to allow for it that I likely wont have time for)

### Albums
GET /api/albums/
- Returns information on all albums

GET /api/albums/:id
- Returns information on an album

POST /api/albums
- Create an album

PUT/DELETE /api/albums/:id
- Edit or Delete an album (debating whether to include this without some sort of community voting system to allow for it that I likely wont have time for)

### Releases
GET /api/releases/
-Returns information on all releases (specific album variants)

GET /api/releases/:id
- Returns information on a release

POST /api/releases/
- Create a release

PUT/DELETE /api/releases/:id
- Edit or Delete an releases (debating whether to include this without some sort of community voting system to allow for it that I likely wont have time for)

