# Server events
Socket events for client to emit

## join-room (id: string, username: string, roomID: number, callback: Function)
* Checks wheter room with _roomID_ exists and if it does - puts player in the room when it's not full.
* Additionally adds user to a map that allows server to access _username_ with an _id_
* _Callback_ function returns a string status: 
> * "ok" - user joined room
> * "not_found" - room with an _roomID_ was not found
> * "full" - room is full
> * "error" - unexpected error

## create-room (callback: Function)
* Creates a room with pseudo-random 6-digit roomID
* _Callback_ returns roomID: Number

## get-users-room (roomID: any, username: String, callback: Function)
* Checks which players are in the room _roomID_
* _username_ variable is used for an order
* _callback_ returns an array of players in room _roomID_. The _username_ is the first element of an array.

## ready (roomID: Number, username: String)
* Sends information to server that user with _username_ in room _roomID_ is ready
* The server emits later that event in room _roomID_ that payer _username_ is ready