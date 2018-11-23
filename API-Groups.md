Getting and managing category and parameter lists (sizes and series)

* [Back API Introdution](Home)
* [GET list groups](#list-groups)
* [ADD groups](#add-groups) filling in branches (with mandatory parameter level_id)
* [UPDATE groups](#update-groups)
* [ADD NEW Categoty](#add-new-category)
* [ADD NEW Property](#add-new-property)
* :new: [DELETE group](#delete-group)

## List groups
### Resource URL
`https://my2can.com/api/v1_groups.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
none

### Example Request
```
GET /api/v1_groups.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "collection": [
            {
                "id": 1,
                "name": "Первая категория",
                "level_id": 4,
                "offerId": 0
            },
            {
                "id": 927,
                "name": "Размеры",
                "level_id": 2,
                "offerId": 0
            },
            {
                "id": 928,
                "name": "31",
                "level_id": 2,
                "offerId": 0
            },
        ],
        "handbooks": {
        "levels": [
                {
                    "id": 2,
                    "name": "размеры",
                    "group_id": 927,
                    "zu": 1
                },
                {
                    "id": 4,
                    "name": "Первая категория",
                    "group_id": 1,
                    "zu": 0
                }
            ],
        "linked_groups": [
                {
                    "id": 10,
                    "groups_parent_id": 1,
                    "groups_id": 1,
                    "ves": 10
                },
                {
                    "id": 1210,
                    "groups_parent_id": 927,
                    "groups_id": 928,
                    "ves": 1210
                },
                {
                    "id": 1211,
                    "groups_parent_id": 927,
                    "groups_id": 929,
                    "ves": 1211
                },
                {
                    "id": 1212,
                    "groups_parent_id": 927,
                    "groups_id": 930,
                    "ves": 1212
                },
                {
                    "id": 1213,
                    "groups_parent_id": 927,
                    "groups_id": 931,
                    "ves": 1213
                },
                {
                    "id": 1214,
                    "groups_parent_id": 927,
                    "groups_id": 932,
                    "ves": 1214
                },
                {
                    "id": 1215,
                    "groups_parent_id": 927,
                    "groups_id": 927,
                    "ves": 9999
                },
            ]
        }
    }
}
```

## Add groups
### Resource URL
`https://my2can.com/api/v1_groups.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**level_id**|yes|bigint(10)|default = null. Level ID.
**groups_parent_id**|no|bigint(10)|default = null. Parent group ID.
**name**|no|varchar(80)|default = null. Name group or value.

### Example Request
```
POST /api/v1_groups.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

level_id=2&groups_parent_id=927&name=45
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 814
    }
}
```

## Update groups
### Resource URL
`https://my2can.com/api/v1_groups.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|no|bigint(10)|default = null. Level ID.
**level_id**|no|bigint(10)|default = null. Parent group ID.
**name**|no|varchar(80)|default = null. Name group or value.
**external_id**|no|varchar(100)|default = null. External group ID.

### Example Request
```
PUT /api/v1_groups.json/918 HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

name=%D1%81%D1%82%D0%B0%D1%80%D1%8B%D0%B52&offerId=10303-1
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 918
    }
}
```


## Add new category
The same method as with ADD groups, except mandatory parameter level_id, if this parameter is not set, a new category tree is created.
### Resource URL
`https://my2can.com/api/v1_category.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**level_id**|no|bigint(10)|default = null. Level ID.
**groups_parent_id**|no|bigint(10)|default = null. Parent group ID.
**name**|no|varchar(80)|default = 'empty'. Name group or value.

### Example Request
```
POST /api/v1_category.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

name=new category
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 814
    }
}
```
## Add new property
The same method as with [ADD groups](#add-groups) except mandatory parameter **level_id** if this parameter is not set, a new properties tree is created. 
### Resource URL
`https://my2can.com/api/v1_property.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**level_id**|no|bigint(10)|default = null. Level ID.
**groups_parent_id**|no|bigint(10)|default = null. Parent group ID.
**name**|no|varchar(80)|default = 'empty'. Name group or value.

### Example Request
```
POST /api/v1_property.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

name=new property
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 815
    }
}
```

## DELETE group
Deleting group (categories or properties). Group is checked in stock and nomenclature, if all conditions match – group is deleted, if not – a corresponding message is displayed. If group contains trees – all nodes are checked before deletion.

### Resource URL
`https://my2can.com/api/v1_groups.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|bigint(10)|default = null. ID for the group to be deleted.

### Example Request
```
DELETE /api/v1_groups.json/1 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
    "status": "success",
        "data": {
           "message": "ID:1 deleted"
        }
}
```

### Error codes
Code|Description
----|----
'04001'|This property is being used, cannot delete
'04002'|No such group in reference