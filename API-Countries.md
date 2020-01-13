* [Back API Introdution](Home)
* [GET list countries not auth](#list-country-not-auth)
* [GET list countries](#list-country)

## List country not auth
Getting the list of countries.
### Resource URL
`https://my2can.com/api/v1_global_country.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Example Request
```
GET /api/v1_global_country.json
Host: my2can.com
Cache-Control: no-cache
Content-Type: application/json
```

## List country
Getting the list of countries.
### Resource URL
`https://my2can.com/api/v1_country.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(10)|default = 0. Receive data from set date. (Time Stamp format - number of milliseconds passed since January 1 1970. Required to refresh data).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_country.json?page=0&count=1&timestamp=0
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
        "id": 3,
        "kg": "4",
        "ng": "Afghanistan",
        "sgrg_id": 7,
        "date": null,
        "time": "",
        "c_code": "AF",
        "timestamp": 0
      }
    ],
    "total": 1,
    "count": 1,
  }
}
```