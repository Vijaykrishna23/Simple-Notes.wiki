# Add a New Note

## Request

**URL** : `POST localhost:<PORT>/api/add`

```
{
 "title" : "title", 
 "description" : "description" 
}
```
## Response

**HTTP Status Code** : `201`
 
```
{
    "_id": ObjectId,
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
}
```

***
# Retrieve All Notes

## Request

**URL** : `POST localhost:<PORT>/api/get`

## Response

**HTTP Status Code** : `200`

```
[ {
    "_id": ObjectId,
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
} , {
    "_id": ObjectId,
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
} , ... ]
```
***
# Retrieve One Note with ID

## Request

**URL** : `POST localhost:<PORT>/api/get/{_id}`

## Response

**HTTP Status Code** : `200`

```
{
    "_id": {_id},
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
}
```
***

# Edit a particular Note with ID

## Request

**URL** : `POST localhost:<PORT>/api/edit/{_id}`

## Response

**HTTP Status Code** : `200`

```
{
    "_id": {_id},
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
}
```
***

# Delete a Note with ID

## Request

**URL** : `POST localhost:<PORT>/api/delete/{_id}`

## Response

**HTTP Status Code** : `204`




