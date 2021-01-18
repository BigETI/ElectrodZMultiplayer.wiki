# ElectrodZ Networking Messages

## Client to server

### `Authenticate`

This message requests an authentication with the server.

| Parameter | Description                                                                                        |
| --------- | -------------------------------------------------------------------------------------------------- |
| `token`   | This parameter contains either nothing or an existing authentication token from client. (Optional) |

#### Example

```json
{
    "type": "Authenticate",
    "token": "HzkMoq7pZIKG38KMDCdjwS4lqsuuUY2r"
}
```

### `ListLobbies`

This message requests listing lobbies.

| Parameters                    | Description                                                                                                                                                     |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `excludeFull`                 | This parameter filters out full lobbies.                                                                                                             (Optional) |
| `name`                        | This parameter contains a filter for names.                                                                                                          (Optional) |
| `minUserCount`                | This parameter specifies the minimal amount of players available to join.                                                                            (Optional) |
| `maxUserCount`                | This parameter specifies the maximal amount of players available to join.                                                                            (Optional) |
| `isStartingGameAutomatically` | This parameter specifies the if a lobby should automatically start a counter to start a new game if a minimal amount of users have joined the lobby. (Optional) |
| `gameMode`                    | This parameter specifies the game mode of the lobby.                                                                                                 (Optional) |
| `gameModeRules`               | This parameter specifies the rules of the specified game mode. See [Game mode rules](#Game-mode-rules)                                               (Optional) |

#### Example

```json
{
    "type": "ListLobbies",
    "excludeFull": true,
    "name": "test",
    "minUserCount": 4,
    "maxUserCount": 8,
    "isStartingGameAutomatically": true,
    "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
    "gameModeRules": {}
}
```

### `ListAvailableGameModes`

This message requests the server to list all available game modes.

| Parameters | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| `name`     | This parameter specifies the game mode to filter. (Optional) |

#### Example

```json
{
    "type": "ListAvailableGameModes",
    "name": "Test"
}
```

### `JoinLobby`

This message requests joining a lobby.

| Parameters  | Description                                      |
| ----------- | ------------------------------------------------ |
| `lobbyCode` | This parameter specifies the lobby code to join. |
| `username`  | This parameter specifies the name of the lobby.  |

#### Example

```json
{
    "type": "JoinLobby",
    "lobbyCode": "PQFA36KJ",
    "username": "My wonderful name"
}
```

### `CreateAndJoinLobby`

This message requests creating and joining a lobby.

| Parameters                    | Description                                                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `username`                    | This parameter specifies your username.                                                                           |
| `lobbyName`                   | This parameter specifies the name of the new lobby.                                                               |
| `gameMode`                    | This parameter specifies the gamem mode in the lobby.                                                             |
| `minUserCount`                | This parameter specifies the minimal amount of users before the lobby starts counting down to start a new game.   |
| `maxUserCount`                | This parameter specifies the maximal amount of users allowed in the lobby of the lobby.                           |
| `isStartingGameAutomatically` | This parameter specifies if the lobby should start automatically if the minimal amount of users joined the lobby. |
| `gameModeRules`               | This parameter specifies the game mode rules in the lobby.                                                        |

#### Example

```json
{
    "type": "CreateAndJoinLobby",
    "username": "BigETI",
    "lobbyName": "My test lobby",
    "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
    "minUserCount": 4,
    "maxUserCount": 8,
    "isStartingGameAutomatically": true,
    "gameModeRules": {}
}
```

### `QuitLobby`

This message quits the current lobby.

*No parameters*

#### Example

```json
{
    "type": "QuitLobby"
}
```

### `ChangeUsername`

This message requests changing your username.

| Parameters    | Description                             |
| ------------- | --------------------------------------- |
| `newUsername` | This parameter specifies your new name. |

#### Example

```json
{
    "type": "ChangeUsername",
    "newUsername": "My new username"
}
```

### `ChangeUserGameColor`

This message requests changing your user game color.

| Parameters         | Description                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| `newUserGameColor` | This parameter specifies the user game color you want to change to. See [Game colors](Game-colors) |

#### Example

```json
{
    "type": "ChangeUserLobbyColor",
    "newUserGameColor": "Default",
}
```

### `ChangeUserLobbyColor`

This message requests changing your user lobby color.

| Parameters          | Description                                                                                           |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| `newUserLobbyColor` | This parameter specifies the user lobby color you want to change to. See [Color format](Color-format) |

#### Example

```json
{
    "type": "ChangeUserLobbyColor",
    "newLobbyColor": "FF7F00",
}
```

### `ChangeLobbyRules`

This message requests what rules should be changed.

| Rules                         | Description                                                                                                                                                    |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                        | This parameter specifies the name of the lobby.                                                                                                     (Optional) |
| `gameMode`                    | This parameter specifies the game mode of the lobby.                                                                                                (Optional) |
| `minUserCount`                | This parameter specifies the minimal amount of users allowed before it starts the game automatically.                                               (Optional) |
| `maxUserCount`                | This parameter specifies the maximal amount of users allowed inside the lobby.                                                                      (Optional) |
| `isStartingGameAutomatically` | This parameter specifies the if a game should automatically start a counter to start a new game if a minimal amount of users have joined the lobby. (Optional) |
| `gameModeRules`               | This parameter specifies the rules of the specified game mode. See [Game mode rules](#Game-mode-rules)                                              (Optional) |

#### Example

```json
{
    "type": "ChangeLobbyRules",
    "excludeFull": true,
    "name": "My test lobby",
    "minUserCount": 4,
    "maxUserCount": 8,
    "isStartingGameAutomatically": true,
    "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
    "gameModeRules": {}
}
```

### `KickUser`

This message requests kicking an user out of your lobby.

| Parameters | Description                                                   |
| ---------- | ------------------------------------------------------------- |
| `userGUID` | This parameter specifies the GUID of a user you want to kick. |
| `reason`   | This parameters pecifies the reason for kicking a user.       |

#### Example

```json
{
    "type": "Kick",
    "userGUID": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "reason": "Now skedaddle!"
}
```

### `StartGame`

This message requests starting a game

| Parameters | Description                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really starts. |

#### Example

```json
{
    "type": "StartGame",
    "time": 5.0
}
```

### `RestartGame`

This message requests restarting your game

| Parameters | Description                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really restarts. |

#### Example

```json
{
    "type": "RestartGame",
    "time": 5.0
}
```

### `StopGame`

This message requests stopping your game

| Parameters | Description                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really stops. |

#### Example

```json
{
    "type": "StopGame",
    "time": 5.0
}
```

### `ClientTick`

| Parameters | Description                                                                     |
| ---------- | ------------------------------------------------------------------------------- |
| `entities` | This parameter specifies entities to update. (See [Entity](#Entity)) (Optional) |

#### Example

```json
{
    "type": "ClientTick",
    "entities": [
        {
            "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
            "position": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "rotation": {
                "w": 1.0,
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "velocity": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "angularVelocity": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "actions" [
                "jump"
            ]
        }
    ]
}
```

### `Error`

| Parameters  | Description                                                            |
| ----------- | ---------------------------------------------------------------------- |
| `errorType` | This parameter specifies the error type. See [Error](Error)            |
| `message`   | This parameter specifies the error message.                 (Optional) |

#### Example

```json
{
    "type": "Error",
    "errorType": "Unknown",
    "message": "An unknown error has occured. :("
}
```

---

## Server to client

### `AuthenticationAcknowledged`

This message acknowledges a client connection.

| Parameters | Description                                                                             |
| ---------- | --------------------------------------------------------------------------------------- |
| `guid`     | This parameter contains either nothing or an existing authentication token from client. |
| `token`    | This parameter specifies the token the requesting user gets.                            |

#### Example

```json
{
    "type": "AuthenticationAcknowledged",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "token": "HzkMoq7pZIKG38KMDCdjwS4lqsuuUY2r"
}
```

### `ListLobbyResults`

This message lists existing lobbies according to the filter options provided by the requester.

| Parameters | Description                                                                                                             |
| ---------- | ----------------------------------------------------------------------------------------------------------------------- |
| `lobbies`  | This parameter contains existing lobbies according to the filter options provided by the requester. See [Lobby](#Lobby) |

#### Example:

```json
{
    "type": "ListLobbyResults",
    "lobbyCode": "PQFA36KJ",
    "name": "My test lobby",
    "minUserCount": 4,
    "maxUserCount": 8,
    "userCount": 1
}
```

### `ListAvailableGameModeResults`

This message lists all available game modes according to the filter options provided by the requester.

| Parameters  | Description                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------------------- |
| `gameModes` | This parameter contains available game modes according to the filter options provided by the requester. |

#### Example:

```json
{
    "type": "ListAvailableGameModeResults",
    "gameModes": [
        "ElectrodZExampleGameResource.GameModes.ExampleGameMode"
    ]
}
```

### `JoinLobbyAcknowledged`

This message signals the requester to join the requested lobby.

| Parameters  | Description                                                                                   |
| ----------- | --------------------------------------------------------------------------------------------- |
| `rules`     | This parameter contains all the rules of the requested lobby. See [Lobby rules](#Lobby-rules) |
| `ownerGUID` | This parameter specifies the GUID of the lobby owner.                                         |
| `users`     | This parameter contains all users inside the requested lobby. See [User](#User)               |

#### Example:

```json
{
    "type": "JoinLobbyAcknowledged",
    "rules": {
        "lobbyCode": "PQFA36KJ",
        "name": "My test lobby",
        "minUserCount": 4,
        "maxUserCount": 8,
        "isStartingGameAutomatically": true,
        "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
        "gameModeRules": {}
    },
    "ownerGUID": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "users": [
        {
            "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
            "gameColor": "Default",
            "name": "My username",
            "lobbyColor": "FF0000"
        }
    ]
}
```

### `LobbyRulesChanged`

| Parameters | Description                                                                      |
| ---------- | -------------------------------------------------------------------------------- |
| `rules`    | This parameter specifies all rules of a lobby. (See [Lobby rules](#Lobby-rules)) |

#### Example:

```json
{
    "type": "LobbyRulesChanged",
    "rules": {
        "lobbyCode": "PQFA36KJ",
        "excludeFull": true,
        "name": "My test lobby",
        "minUserCount": 4,
        "maxUserCount": 8,
        "isStartingGameAutomatically": true,
        "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
        "gameModeRules": {}
    }
}
```

### `UserJoined`

This message signals an user joining the lobby.

| Parameters | Description                              |
| ---------- | ---------------------------------------- |
| `guid`     | This parameter specifies the user GUID.  |
| `name`     | This parameter specifies the username.   |
| `color`    | This parameter specifies the user color. |

#### Example:

```json
{
    "type": "UserJoined",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "gameColor": "Default",
    "name": "My username",
    "lobbyColor": "FF7F00"
}
```

### `UserLeft`

This message signals an user being disconnected from the lobby.

#### Example:

```json
{
    "type": "UserLeft",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "reason": "Now skedaddle!"
}
```

| Parameters | Description                                               |
| ---------- | --------------------------------------------------------- |
| `guid`     | This parameter specifies the user GUID.                   |
| `reason`   | This parameter specifies the the reason of disconnection. |

### `UsernameChanged`

This message signals a username being changed.

| Parameters    | Description                                |
| ------------- | ------------------------------------------ |
| `guid`        | This parameter specifies the user GUID.    |
| `newUsername` | This parameter specifies the new username. |

#### Example:

```json
{
    "type": "UsernameChanged",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "newUsername": "My new username"
}
```

### `UserGameColorChanged`

This message signals an user game color being changed.

| Parameters     | Description                                       |
| -------------- | ------------------------------------------------- |
| `guid`         | This parameter specifies the user GUID.           |
| `newGameColor` | This parameter specifies the new user game color. |

#### Example:

```json
{
    "type": "UserGameColorChanged",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "newGameColor": "Default"
}
```

### `UserLobbyColorChanged`

This message signals an user lobby color being changed.

| Parameters      | Description                                        |
| --------------- | -------------------------------------------------- |
| `guid`          | This parameter specifies the user GUID.            |
| `newLobbyColor` | This parameter specifies the new user lobby color. |

#### Example:

```json
{
    "type": "UserLobbyColorChanged",
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "newLobbyColor": "FF0000"
}
```

### `GameStartRequested`

This message signals that the lobby has requested starting the game.

| Parameters | Description                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really starts. |

#### Example

```json
{
    "type": "GameStartRequested",
    "time": 5.0
}
```

### `GameRestartRequested`

This message signals that the lobby has requested restarting the game.

| Parameters | Description                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really restarts. |

#### Example

```json
{
    "type": "GameRestartRequested",
    "time": 5.0
}
```

### `GameStopRequested`

This message signals that the lobby has requested stopping the game.

| Parameters | Description                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| `time`     | This parameters specifies how much time in seconds should be counted down, until the game really stops. |

#### Example

```json
{
    "type": "GameStopRequested",
    "time": 5.0
}
```

### `GameStarted`

This message signals that the game is starting.

*No parameters*

#### Example

```json
{
    "type": "GameStarted"
}
```


### `GameRestarted`

This message signals that the game is restarting.

*No parameters*

#### Example

```json
{
    "type": "GameRestarted"
}
```


### `GameStopped`

This message signals that the game is stopping.

*No parameters*

#### Example

```json
{
    "type": "GameStopped"
}
```

### `ServerTick`

This message signals a synchronisation tick.

| Parameters | Description                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| `time`     | This parameter specifies the time that has passed.                                                      |
| `entities` | This parameter contains all entities that have changed their state within a tick. See [Entity](#Entity) |

#### Example:

```json
{
    "type": "ServerTick",
    "entities": [
        {
            "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
            "position": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "rotation": {
                "w": 1.0,
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "velocity": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "angularVelocity": {
                "x": 0.0,
                "y": 0.0,
                "z": 0.0
            },
            "actions" [
                "jump"
            ]
        }
    ]
}
```

### `GameEnded`

This message signals that the game has ended.

| Parameters | Description                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| `users`    | This parameter contains all users participated at this game. See [Game end user data](#Game-end-user-data) |

#### Example:

```json
{
    "type": "EndGame",
    "users": [
        {
            "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
            "results" : {
                "score": 1337,
                "kills": 420,
                "deaths": 69,
                "hasWon": true
            }
        }
    ]
}
```

### `Error`

This message signals an error.

| Parameters  | Description                                                            |
| ----------- | ---------------------------------------------------------------------- |
| `errorType` | This parameter specifies the error type. See [Error](Error)            |
| `message`   | This parameter specifies the error message.                 (Optional) |

#### Example:

```json
{
    "type": "Error",
    "errorType": "unknown",
    "message": "An unknwon error has occured. :("
}
```

### 3D vector

| Parameters | Description                                             |
| ---------- | ------------------------------------------------------- |
| `x`        | This parameter specifies the X component of the vector. |
| `y`        | This parameter specifies the Y component of the vector. |
| `z`        | This parameter specifies the Z component of the vector. |

#### Example:

```json
{
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
}
```

### Color format

Color format is an hexadecimal representation of a color using RGB24 by describing each channel as a single byte.

#### Syntax

```
<Red><Green><Blue>
```

- Red: (from 00 to FF)
- Green: (from 00 to FF)
- Blue: (from 00 to FF)

#### Example

```
FF7F00
```

Orange color

### Entity

Entities describe objects in a game world, where they can be interacted with.

| Parameters        | Description                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| `guid`            | This parameter specifies the GUID of the entity.          See [3D vector](#3D-vector)     (optional) |
| `position`        | This parameter specifies the new entity position.         See [3D vector](#3D-vector)     (optional) |
| `rotation`        | This parameter specifies the new entity rotation.         See [3D vector](#3D-vector)     (optional) |
| `velocity`        | This parameter specifies the new entity velocity.         See [3D vector](#3D-vector)     (optional) |
| `angularVelocity` | This parameter specifies the new entity angular velocity. See [Quaternion](#Quaternion)   (optional) |
| `color`           | This parameter specifies the new entity color.            See [Game colors](#Game-colors) (optional) |

#### Example:

```json
{
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "position": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "rotation": {
        "w": 1.0,
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "velocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "angularVelocity": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
    },
    "color": "World00"
}
```

### Error types

| Errors                    | Description                              |
| ------------------------- | ---------------------------------------- |
| `UnknownMessage`          | Unknown message error.                   |
| `NotSupportedMessage`     | Message type is not supported.           |
| `InvalidMessageParameter` | Invalid message parameter has been sent. |

### Game actions

| Game actions  | Description              |
| ------------- | ------------------------ |
| `ChangeWorld` | Change world game action |
| `ChangeColor` | Change color game action |
| `Jump`        | Jump game action         |

### Game colors

| Game actions | Description       |
| ------------ | ----------------- |
| `Default`    | Default color     |
| `World00`    | World 0 variant 0 |
| `World01`    | World 0 variant 1 |
| `World10`    | World 1 variant 0 |
| `World11`    | World 1 variant 1 |

### Lobby rules

| Rules                         | Description                                                                                                                                         |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lobbyCode`                   | This parameter specifies the code of the lobby.                                                                                                     |
| `name`                        | This parameter specifies the name of the lobby.                                                                                                     |
| `minUserCount`                | This parameter specifies the minimal amount of users allowed before it starts the game automatically.                                               |
| `maxUserCount`                | This parameter specifies the maximal amount of users allowed inside the lobby.                                                                      |
| `isStartingGameAutomatically` | This parameter specifies the if a game should automatically start a counter to start a new game if a minimal amount of users have joined the lobby. |
| `gameMode`                    | This parameter specifies the game mode of the lobby.                                                                                                |
| `gameModeRules`               | This parameter specifies the rules of the specified game mode. See [Game mode rules](#Game-mode-rules)                                              |

#### Example

```json
{
    "lobbyCode": "PQFA36KJ",
    "excludeFull": true,
    "name": "My test lobby",
    "minUserCount": 4,
    "maxUserCount": 8,
    "isStartingGameAutomatically": true,
    "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
    "gameModeRules": {}
}
```

### Lobby

| Parameters                    | Description                                                                                                                                                 |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lobbyCode`                   | This parameter specifies the code of the lobby.                                                                                                             |
| `name`                        | This parameter specifies the name of the lobby.                                                                                                             |
| `minUserCount`                | This parameter specifies the minimal amount of users before the lobby starts counting down to start a new game.                                             |
| `maxUserCount`                | This parameter specifies the maximal amount of users allowed in the lobby of the lobby.                                                                     |
| `isStartingGameAutomatically` | This parameter specifies if the lobby should start counting down to start a game automatically, if the minimal amount of users threshold has been exceeded. |
| `gameMode`                    | This parameter specifies the gamem mode in the lobby.                                                                                                       |
| `gameModeRules`               | This parameter specifies the game mode rules in the lobby.                                                                                                  |
| `userCount`                   | This parameter specifies the amount of users in the lobby.                                                                                                  |

#### Example

```json
{
    "lobbyCode": "PQFA36KJ",
    "name": "My test lobby",
    "minUserCount": 4,
    "maxUserCount": 8,
    "gameMode": "ElectrodZExampleGameResource.GameModes.ExampleGameMode",
    "gameModeRules": {},
    "userCount": 1
}
```

### Quaternion

A Quaternion for example describes the rotation of an entity.

| Parameters | Description                                                 |
| ---------- | ----------------------------------------------------------- |
| `x`        | This parameter specifies the X component of the quaternion. |
| `y`        | This parameter specifies the Y component of the quaternion. |
| `z`        | This parameter specifies the Z component of the quaternion. |
| `w`        | This parameter specifies the W component of the quaternion. |

#### Example:

```json
{
    "x": 0.0,
    "y": 0.0,
    "z": 0.0,
    "w": 1.0
}
```

### User

| Parameters   | Description                                    |
| ------------ | ---------------------------------------------- |
| `guid`       | This parameter specifies the user GUID.        |
| `gameColor`  | This parameter specifies the user game color.  |
| `name`       | This parameter specifies the username.         |
| `lobbyColor` | This parameter specifies the user lobby color. |

#### Example

```json
{
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "name": "My username"
}
```

### Game end user data

| Parameters | Description                                                                      |
| ---------- | -------------------------------------------------------------------------------- |
| `guid`     | This parameter specifies the user GUID.                                          |
| `results`  | Any key value pair set is allowed here. A game mode for example can define them. |

#### Example

```json
{
    "guid": "aeefe0df-900c-4bd5-9289-7db0d9d899ac",
    "result": {
        "score": 1337,
        "kills": 420,
        "deaths": 69,
        "hasWon": true
    }
}
```