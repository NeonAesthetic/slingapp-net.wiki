The Sling application features a minimal API.  The API base endpoint is `/api/`.  The API only responds to GET and POST requests, no method overrides are supported.  Just like other REST-like APIs, GET should be used for most endpoints where data is not sent to the server, and POST should be used for any endpoint that receives data, especially if there are passwords involved.

# Rooms
## Get a single Room
```
GET /api/room/:roomid
```
### Response

```json
{
    "Type": "Room",
    "RoomID": "14941491780896592825",
    "RoomName": "Example Room",
    "Creator": "14941491776140793877",
    "Participants": 1,
    "URL": "\/rooms\/14941491780896592825"
}
```

## Create a Room

```
GET /api/room/new/:roomname
```
### Response
```json
{
    "success": true,
    "room": {
        "Type": "Room",
        "RoomID": "14941491781675991904",
        "RoomName": "Example Room",
        "Creator": "14941491776140793877",
        "Participants": 1,
        "URL": "\/rooms\/14941491781675991904"
    }
}
```

## Join a Room
```
GET /api/room/join/:invitecode/
```
### Response
```json
{
    
}
``` 


