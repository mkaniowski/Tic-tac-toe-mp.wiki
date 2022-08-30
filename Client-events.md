# Server events
Socket events for server to emit

## user-join (username: string, roomID: Number)
* Sets state _players.player2_ to _username_

## user-leave (username: string, roomID: Number)
* Sets state _players.player2_ to ''
* Sets state _readyP2_ to false

## users-room (users: Array<any>)
* It follows server event "get-users-room"
* Sets state _players_ accordingly to the array _users_

## ready (user: string)
* Sets state _readyP2_ to _!readyP2_
