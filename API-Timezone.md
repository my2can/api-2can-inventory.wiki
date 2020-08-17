* [Back API Introdution](Home)
* [GET list timezones by country code](#list-timezones-by-country-code)

## List timezones by country code
Getting the list of timezones.
### Resource URL
`https://my2can.com/api/v1_timezone.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**country_code**|no|int(10)|default = 0. Receive data from set date. (Time Stamp format - number of milliseconds passed since January 1 1970. Required to refresh data).

### Example Request
```
GET /api/v1_timezone.json?country_code=BY&locale=en_US
Host: my2can.com
Cache-Control: no-cache
Content-Type: application/json
```
### Example Result
```JSON
{
  "status": "success",
  "data": {
    "collection": [
      {
        "zone_id": "82",
        "country_code": "BY",
        "zone_name": "Europe\/Minsk",
        "local_time": "17:05"
      }
    ],
    "total": 1,
    "count": 1
  }
}
```