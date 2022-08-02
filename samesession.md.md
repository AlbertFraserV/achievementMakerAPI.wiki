# Game Session
------------------------------

## Get Memory Addresses

**URL** : `/api/gamesession.php`

**URL Parameters** : 
* `query_type=memory`
* `game_key=[int]` where game_key is the key that identifies the unique game within the database.

**Data**: `{}`

## Success Response

**Condition** : If the game exists in the database and has memory addresses.

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/acheditor.php?game_key=1&query_type=memory`

**Content example**

```json
[
  {
    "mem_game_key": 1,
    "mem_key": 1,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Pistol Ammo",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 2,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Health",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 3,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Armor",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 4,
    "mem_type": "char",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x2AF69C",
    "mem_pointer_flag": 0,
    "mem_pointer_cnt": 0,
    "mem_name": "Main Menu Flag",
    "mem_comments": "0 - In Menu; 97 - In game"
  }
]
```

----------------------------------

## Get Memory Addresses

**URL** : `/api/gamesession.php`

**URL Parameters** : 
* `query_type=memory`
* `game_key=[int]` where game_key is the key that identifies the unique game within the database.

**Data**: `{}`

## Success Response

**Condition** : If the game exists in the database and has memory addresses.

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/acheditor.php?game_key=1&query_type=memory`

**Content example**

```json
[
  {
    "mem_game_key": 1,
    "mem_key": 1,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Pistol Ammo",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 2,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Health",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 3,
    "mem_type": "long long",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x1A9120",
    "mem_pointer_flag": 1,
    "mem_pointer_cnt": 2,
    "mem_name": "Armor",
    "mem_comments": ""
  },
  {
    "mem_game_key": 1,
    "mem_key": 4,
    "mem_type": "char",
    "mem_module": "DoomLib.dll",
    "mem_base": "0x2AF69C",
    "mem_pointer_flag": 0,
    "mem_pointer_cnt": 0,
    "mem_name": "Main Menu Flag",
    "mem_comments": "0 - In Menu; 97 - In game"
  }
]
```