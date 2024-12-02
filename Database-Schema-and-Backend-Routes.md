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

### Users

GET /api/users/