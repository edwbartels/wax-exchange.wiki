# Database Schema and Backend Routes
## Database Schema
![image](https://github.com/user-attachments/assets/84a9d3e0-42cb-4326-84d7-ede86cb72db8)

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

### Users

GET /api/users/
- Returns all users (200)

GET /api/users/{user_id: int}
- Returns (200) single user object

GET /api/users/dashboard
- Returns (200) all user associated info for dashboard rendering

GET /api/users/items
- Returns (200) all user owned items

GET /api/users/items/unlisted
- Returns (200) all user items NOT currently listed for sale

GET /api/users/listings
- Returns (200) all user owned listings

GET /api/users/orders
- Returns (200) all user owned orders

### Artists
GET /api/artists
- Returns (200) all artists

GET /api/artists/{artist_id}
- Returns (200) artist by id

POST /api/artists
- Returns (200) created artist object

### Albums
GET /api/albums
- Returns (200) all albums

GET /api/albums/{album_id}
- Returns (200) album by id

GET /api/albums/artist/{artist_id}
- Returns (200) all albums of artist by artist id

### Releases
GET /api/releases
- Returns (200) all releases

GET /api/releases/{release_id}
- Returns (200) release by id

GET /api/releases/album/{album_id}
- Returns (200) all releases of album by album id

GET /api/releases/artist/{artist_id}
- Returns (200) all releases of artist by artist id

### Items
GET /api/items
- Returns (200) all items

GET /api/items/full
- Returns (200) all items (more detailed objects)

GET /api/items/{item_id}
- Returns (200) item by id

POST /api/items
- Returns (200) created item object

DELETE /api/items/{item_id}
- Returns (200) item deleted successfully

### Listings
GET /api/listings
- Returns (200) all listings

GET /api/listings/full
- Returns (200) all listings (more detailed objects)

GET /api/listings/{listing_id}
- Returns (200) listing by id

GET /api/listings/artist/{artist_id}
- Returns (200) all listings of artist by artist id

GET /api/listings/album/{album_id}
- Returns (200) all listings of album by album id

GET /api/listings/releases/{release_id}
- Returns (200) all listings of release by release id

POST /api/listings
- Returns (200) created listing object

PUT /api/listings
- Returns (200) updated listing object

DELETE /api/listings
- Returns (200) listing deleted successfully

### Orders
GET /api/orders
- Returns (200) all orders

GET /api/orders/{order_id}
- Returns (200) order by id

POST /api/orders
- Returns (200) created order object

### Watchlist
GET /api/watchlist/releases
- Returns (200) all releases on current user's watchlist

GET /api/watchlist/listings
- Returns (200) all listings on current user's watchlist

GET /
- Read Root

GET /{full_path}
0 Serve Frontend