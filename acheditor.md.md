# Achievement Editor
------------------------------

## Get Game Information

**URL** : `/api/acheditor.php`

**Method** : `GET`

**URL Parameters** : 
* `query_type=game`
* `game_key=[int]` (Optional) This will return the information about a specific game. Omitting this will return all games.

## Success Response

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/acheditor.php?game_key=1&query_type=game`

**Content example**

```json
[
  {
    "game_key": 1,
    "game_name": "The Ultimate DOOM",
    "game_exe": "DOOM.exe"
  },
  {
    "game_key": 2,
    "game_name": "The Ultimate DOOM (DOS)",
    "game_exe": "dosbox.exe"
  }
]
```

----------------

## Get Game Information

**URL** : `/api/acheditor`

**Method** : `GET`

**URL Parameters** : 
* `query_type=memory`
* `game_key=[int]` This will return all details about the base memory addresses stored for a game.

## Success Response

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/acheditor.php?game_key=1&query_type=memory`

**Content example**

```json
[
  {
    "game_key": 1,
    "game_name": "The Ultimate DOOM",
    "game_exe": "DOOM.exe"
  },
  {
    "game_key": 2,
    "game_name": "The Ultimate DOOM (DOS)",
    "game_exe": "dosbox.exe"
  }
]
```