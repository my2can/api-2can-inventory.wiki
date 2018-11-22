* [Back API Introdution](8c09fa528356c4de8fb8)
* [GET list settings](#list-settings)
* [GET setting](#get-setting)

## List settings
### Resource URL
`https://storencash.com/api/v1_setting.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(11)|default = 0. Получить данные с данной даты (Time Stamp формат - количество миллисекунд с 1 января 1970 года. Необходим для получения обновленных данных).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_setting.json?page=0&count=20&timestamp=1474277290 HTTP/1.1
Host: storencash.com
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
        "id": 11,
        "noid": "NDS",
        "name": "Учет НДС",
        "lset": "1",
        "cset": "",
        "mset": "[\"10\",\"5\"]"
      },
    ],
    "total": 1,
    "count": 1
  }
}
```


## GET setting
Получение значения настройки организации по коду настройки (country - страна организации)
### Resource URL
`https://my2can.com/api/v1_setting.json/country`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`
### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|no|varchar(20)|default = ''. Код настройки организации. Список кодов доступен в методе List settings

### Example Request
```
GET /api/v1_setting.json/country HTTP/1.1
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
    "model": [
      {
      "id": 1,
      "sgrg_id": 7,
      "kg": "643",
      "ng": "Russia",
      "date": null,
      "time": "",
      "isDel": 0,
      "c_code": "RU",
      "timestamp": 0
      }
    ],
  }
}
```