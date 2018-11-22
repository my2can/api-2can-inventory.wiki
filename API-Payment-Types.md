* [Back API Introdution](8c09fa528356c4de8fb8)

## List payment types
Получение списка типов платежей. Если передать параметр timestamp то получим список измененных(добавленных) с момента времени переданного в timestamp. Максимально передается 1000 записей.
### Resource URL
`https://my2can.com/api/v1_paytypes.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(10)|default = 0. Получить данные с данной даты (Time Stamp формат - количество миллисекунд с 1 января 1970 года. Необходим для получения обновленных данных).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_paytypes.json?page=0&count=2&timestamp=1474247810 HTTP/1.1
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
        "id": 0,
        "name": "Безналичные",
        "localization_key_name": "PAY_TYPE0",
        "isDel": 0,
        "date": "2017-11-07",
        "time": "14:15:07",
        "timestamp": 1510042507
      }
    ],
    "total": 1,
    "count": 1,
  }
}
```