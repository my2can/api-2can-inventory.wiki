* [Back API Introdution](Home)
* [GET list](#Get-list)
* [ADD transaction](#add-transaction)

## Get list
Getting list drawer operation or(and) shift.
### Resource URL
`https://my2can.com/api/v1_cash.json`

## Add transaction
Add list or record shift or(and) drawer operation.
### Resource URL
`https://my2can.com/api/v1_cash.json`

### Parameters
Name|Require|Type|Description
----|----|----|----
**action**|no|varchar|default = null. Action may be have value "shift" or "operations".

### Example Request
```
    POST /api/v1_cash.json HTTP/1.1
    token: 050603d3386ce979372833298a022c3a
    Content-Length: 486
    Host: my2can.com
    Content-Type: application/json

    {
    "shift":[
    {"shift_hash":3, "number":3, "staff_id": 1, "device_name": "test", "device_serial": "dd33", "create_timestamp": 1449963719, "open_timestamp": 1449963119, "close_timestamp": 1449963219}],
    "operations":[{"id":3, "shift_hash":3, "type": 1, "timestamp": 1449963219, "amount": 1000.00, "recipient": "stepun@gmail.com", "reason": 0},
    {"id":4, "shift_hash":3, "type": 1, "timestamp": 1449963219, "amount": 2000.00, "recipient": "stepun@gmail.com", "reason": 0}]
    }
```
