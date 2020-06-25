Welcome to the Simple-Notes wiki!

# What is in the Simple-Notes ?

Simple-Notes is a project which can perform CRUD operations 
All four operations are implemented in Simple-Notes

# Create Operation

## Request

**URL** : `POST localhost:<PORT>/api/add`

BODY : 
```
{
 "title" : "title", 
 "description" : "description" 
}
```
## Response

**HTTP Status Code** : `201`

**BODY** :  
```
{
    "_id": ObjectId,
    "title": "title",
    "description": "description",
    "modified": Date,
    "__v": 0
}
```

```
***
# Read Operation

## Request

**URL** : `POST localhost:<PORT>/api/get`

## Response

**HTTP Status Code** : `200`

**BODY** : 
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
## Request

**URL** : `POST localhost:<PORT>/api/get/{_id}`

## Response

**HTTP Status Code** : `200`

**BODY** :  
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





