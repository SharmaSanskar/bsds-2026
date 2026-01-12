# Homework 1a

## What I Did
Built a simple REST API using Go and the Gin framework. The API manages a collection of jazz albums stored in memory.

## How to Run

1. Install dependencies:
```bash
go get .
```

2. Start the server:
```bash
go run .
```

3. Test with curl (open another terminal):
```bash
# Get all albums
curl http://localhost:8080/albums

# Get one album
curl http://localhost:8080/albums/2

# Add new album
curl http://localhost:8080/albums \
    --header "Content-Type: application/json" \
    --request "POST" \
    --data '{"id": "4","title": "The Modern Sound of Betty Carter","artist": "Betty Carter","price": 49.99}'
```

## API Endpoints

- `GET /albums` - Get all albums
- `GET /albums/:id` - Get album by ID
- `POST /albums` - Add a new album

