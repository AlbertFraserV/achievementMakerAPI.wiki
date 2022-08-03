# Users
------------------------------

## Get User Information

**URL** : `/api/user.php`

**Method** : `GET`

**URL Parameters** : 
* `user_key=[int]` An integer that identifies a unique user.
* `user_name=[string]` A string that identifies a unique user.
* `limit=[int]` (Optional) An integer that that controls how many results are returned. There is a default value of 10.

**Notes** : 
* If no query parameter is passed or if just the `limit` query parameter is passed, then all users will be returned.
* If both `user_key` and `user_name` are passed then it will default to searching by `user_key`.

## Success Response

**Code** : `200 OK`

**Examples** : 
* `https://www.blipgaming.xyz/api/user.php?limit=2`
* `https://www.blipgaming.xyz/api/user.php?user_key=51`
* `https://www.blipgaming.xyz/api/user.php?user_name=test`

**Content example**

```json
[
  {
    "user_key": 1,
    "user_name": "test"
  },
  {
    "user_key": 2,
    "user_name": "test2"
  }
}
```
