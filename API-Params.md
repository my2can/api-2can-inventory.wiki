Product nomenclature parameters

* [Back API Introdution](Home)
* [DELETE param](#delete-param)

## DELETE param
Parameter is checked in product nomenclature and balance before deletion.

### Resource URL
`https://my2can.com/api/v1_param.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|bigint(10)|default = null. ID of parameter that is being deleted.

### Example Request
```
DELETE /api/v1_param.json/1 HTTP/1.1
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
'19001'|Parameter not found
'19002'|Parameter is in the nomenclature
'19003'|Parameter is in the balance