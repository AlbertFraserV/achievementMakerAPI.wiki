# Game Session

## Get Memory Addresses

**URL** : `/api/gamesession.php`

**URL Parameters** : 
* `query_type=memory`
* `game_key=[int]` where game_key is the key that identifies the unique game within the database.

**Data**: `{}`

## Success Response

**Condition** : If Account exists and Authorized User has required permissions.

**Code** : `200 OK`

**Content example**

```json
{
    "id": 345,
    "name": "Super Account",
    "enterprise": false,
    "url": "http://testserver/api/accounts/345/"
}
```