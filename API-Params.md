Параметры номенклатуры
* [Back API Introdution](8c09fa528356c4de8fb8)
* [DELETE param](#delete-param)

## DELETE param
Перед удалением проверяется параметр на наличие его в номенклатуре и остатках.

### Resource URL
`https://storencash.com/api/v1_param.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|bigint(10)|default = null. Идентификатор удаляемого параметра.

### Example Request
```
DELETE /api/v1_param.json/1 HTTP/1.1
Host: storencash.com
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
'19001'|Параметр не найден
'19002'|Параметр присутсвует в номенклатуре
'19003'|Параметр присутсвует в остатках