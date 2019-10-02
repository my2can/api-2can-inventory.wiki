* [Back API Introdution](Home)
* [GET list settings](#list-settings)
* [GET setting by name](#get-setting-by-name)
* [UPDATE setting by name](#update-setting-by-name)

## List settings
### Resource URL
`https://my2can.com/api/v1_setting.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(11)|default = 0. Receive data from set date. (Time Stamp format - number of milliseconds passed since January 1 1970. Required to refresh data).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_setting.json?page=0&count=20&timestamp=1474277290 HTTP/1.1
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


## GET setting by name
Get the value by name settings ex. (country – company’s country)
### Resource URL
`https://my2can.com/api/v1_setting.json/<SETTING_NAME>`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`
### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|no|varchar(20)|default = ''. Company settings code. The list of codes available in ‘List settings’ method

### Valid Names
Name|Description
----|----
**country**|Organization country
**timezone**|Organization timezone
**organization**|Description fields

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

## UPDATE setting by name
UPDATE the value by name settings ex. (IDSDK)
### Resource URL
`https://my2can.com/api/v1_setting.json/<SETTING_NAME>`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`
### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|no|varchar(20)|default = ''. Company settings code. The list of codes available in ‘List settings’ method

### Valid Names
Name|Description
----|----
**cset**|Value param

### Example Request
```
PUT /api/v1_setting.json/IDSDK HTTP/1.1
 Host: my2can.com
 User-Agent: insomnia/6.6.2
 Cookie: sklad=o1tfl19t17r6t1vccpf8kq3j8d
 token: 050603d3386ce979372833298a022c3a
 Content-Type: application/json
 Accept: */*
 Content-Length: 20

 {
 	"cset": "12345"
 }
```
### Error codes
cset - empty
```
    {
      "code": "99001",
      "message": "Parameter cset can't be empty"
    }
```
cset - Max allowed value 100
```
    {
      "code": "99008",
      "message": "The size of the cset parameter is out of range for Max allowed value: 100"
    }
```
ID incorrect
```
    {
      "code": "99004",
      "message": "An invalid parameter was passed IDSDK2QW"
    }
```
### Error example
```
Request:
 PUT /api/v1_setting.json/IDSDK HTTP/1.1
 Host: my2can.com
 User-Agent: insomnia/6.6.2
 Cookie: sklad=ludi0s76su489i93ns03apb0jt
 token: 050603d3386ce979372833298a022c3a
 Content-Type: application/json
 Accept: */*
 Content-Length: 4
 {}

Response:
{
  "errors": [
    {
      "code": "99001",
      "message": "Parameter cset can't be empty"
    }
  ],
  "status": "fail",
  "message": "Parameter cset can't be empty\n\n",
  "base_id": 3
}