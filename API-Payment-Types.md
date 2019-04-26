* [Back API Introdution](Home)

## Payment types list 
Receiving payment types list. By sending timestamp parameter we will receive a list of payments modified (added) since time set in timestamp. Max 1000 entries per request.

### Resource URL
`https://my2can.com/api/v1_paytypes.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(10)|default = 0. Receive data from set date. (Time Stamp format - number of milliseconds passed since January 1 1970. Required to refresh data).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Payment types
ID|Description
----|----
0|Non-cash
1|Cash
2|Bank card
3|Incoming payments accounting
4|Sberbank online
5|Payment by link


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