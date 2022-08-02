# Game Session
------------------------------

## Get Memory Addresses

**URL** : `/api/gamesession.php`

**Method** : `GET`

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

## Get User's Locked Achievements

**URL** : `/api/gamesession.php`

**Method** : `GET`

**URL Parameters** : 
* `query_type=locked_achs`
* `game_key=[int]` where game_key is the key that identifies the unique game within the database.
* `user_key=[int]` where user_key is the key that identified a unique user within the database.

## Success Response

**Condition** : If the game and user exists in the database.

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/gamesession.php?query_type=locked_achs&game_key=1&user_key=51`

**Content example**

```json
[
  {
    "ach_key": 1,
    "al_key": 1,
    "al_mem_key": 1,
    "al_mem_bool_type": "&lt;",
    "al_mem_comp": null,
    "al_mem_comp_type": "delta",
    "ach_desc": "Fire a gun",
    "al_final_data_type": "int",
    "al_relation_key": 0,
    "al_trigger_type": 0,
    "al_unlock_order": 0,
    "al_target_cnt": 0
  },
  {
    "ach_key": 1,
    "al_key": 2,
    "al_mem_key": 4,
    "al_mem_bool_type": "=",
    "al_mem_comp": 0,
    "al_mem_comp_type": "value",
    "ach_desc": "Fire a gun",
    "al_final_data_type": "char",
    "al_relation_key": 0,
    "al_trigger_type": 3,
    "al_unlock_order": 0,
    "al_target_cnt": 0
  }
]
```

----------------------------------

## Get User's Achievement Progress

**URL** : `/api/gamesession.php`

**Method** : `GET`

**URL Parameters** : 
* `query_type=ach_prog`
* `game_key=[int]` where game_key is the key that identifies the unique game within the database.
* `user_key=[int]` where user_key is the key that identified a unique user within the database.

## Success Response

**Condition** : If the game and user exists in the database.

**Code** : `200 OK`

**Example** : `https://www.blipgaming.xyz/api/gamesession.php?query_type=ach_prog&game_key=1&user_key=51`

**Content example**

```json
[
  {
    "ach_key": 1,
    "al_key": 1,
    "al_mem_key": 1,
    "al_mem_bool_type": "&lt;",
    "al_mem_comp": null,
    "al_mem_comp_type": "delta",
    "ach_desc": "Fire a gun",
    "al_final_data_type": "int",
    "al_relation_key": 0,
    "al_trigger_type": 0,
    "al_unlock_order": 0,
    "al_target_cnt": 0
  },
  {
    "ach_key": 1,
    "al_key": 2,
    "al_mem_key": 4,
    "al_mem_bool_type": "=",
    "al_mem_comp": 0,
    "al_mem_comp_type": "value",
    "ach_desc": "Fire a gun",
    "al_final_data_type": "char",
    "al_relation_key": 0,
    "al_trigger_type": 3,
    "al_unlock_order": 0,
    "al_target_cnt": 0
  }
]
```

----------------------------------

## Trigger an achievement unlock for a user.

**URL** : `/api/gamesession.php`

**Method** : `POST`

**URL Parameters** : 
* `query_type=unlock_ach `
* `ach_key=[int]` where ach_key is the key that identifies the unique achievement within the database.
* `user_key=[int]` where user_key is the key that identified a unique user within the database.

**Example** : `https://www.blipgaming.xyz/api/gamesession.php?query_type=unlock_ach&ach_key=1&user_key=51`

----------------------------------

## Update the progress for a cumulative achievement

**URL** : `/api/gamesession.php`

**Method** : `POST`

**URL Parameters** : 
* `query_type=memory`
* `ach_key=[int]` where ach_key is the key that identifies the unique achievement within the database.
* `user_key=[int]` where user_key is the key that identified a unique user within the database.
* `unlocked_flag=[bit]` where unlocked_flag is 1 or 0, if that cumulative requirement has been satisfied.
* `progress=[int]` where progress is the total progress that has been made on that achievement.
* `al_key=[int]` where al_key is the Achievement Logic Key, a key that uniquely identifies that piece of logic for an achievement

**Example** : `https://www.blipgaming.xyz/api/gamesession.php?query_type=unlock_ach&ach_key=1&user_key=51&unlocked_flag=1&progress=5&al_key=1`


----------------------------------

## Marks a game as started

**URL** : `/api/gamesession.php`

**Method** : `POST`

**URL Parameters** : 
* `query_type=memory`
* `ach_key=[int]` where ach_key is the key that identifies the unique achievement within the database.
* `user_key=[int]` where user_key is the key that identified a unique user within the database.
* `unlocked_flag=[bit]` where unlocked_flag is 1 or 0, if that cumulative requirement has been satisfied.
* `progress=[int]` where progress is the total progress that has been made on that achievement.
* `al_key=[int]` where al_key is the Achievement Logic Key, a key that uniquely identifies that piece of logic for an achievement

**Example** : `https://www.blipgaming.xyz/api/gamesession.php?query_type=unlock_ach&ach_key=1&user_key=51&unlocked_flag=1&progress=5&al_key=1`

