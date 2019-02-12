* [Back API Introdution](Home)
* [GET list shift](#Get-list-shift)
* [GET list operations](#Get-list-operations)
* [ADD transaction](#add-transaction)

## Get list shift
Getting list shift.
### Resource URL
`https://my2can.com/api/v1_cash.json`
### Parameters
Name|Require|Type|Description
----|----|----|----
**action**|no|varchar|default = shift.
**open_timestamp**|no|int|default = null. Timestamp open operation or range begin to end. See example.
**close_timestamp**|no|int|default = null. Timestamp close operation or range begin to end. See example.
**staff_id**|no|int|default = null. ID Staff by API Staff
**device_serial**|no|varchar|default = null. Device serial number.

### Example Request
```
GET /api/v1_cash.json?action=shift&open_timestamp[]=1549961430&open_timestamp[]=1549964430 HTTP/1.1
token: 050603d3386ce979372833298a022c3a
Host: my2can.com
```

## Get list operations
Getting list drawer operation.
### Resource URL
`https://my2can.com/api/v1_cash.json`
### Parameters
Name|Require|Type|Description
----|----|----|----
**action**|yes|varchar|default = shift.
**timestamp**|no|int|default = null. Timestamp operation or range begin to end. See example.
**type**|no|int|default = null. Operation type must be 1 or 2.
**reason**|no|int|default = null. The reason for the operation
**shift_number**|no|varchar|default = null. Shift number.
**device_serial**|no|varchar|default = null. Device serial number.

### Example Request
```
GET /api/v1_cash.json?action=operations&timestamp[]=1549961430&timestamp[]=1549964430 HTTP/1.1
token: 050603d3386ce979372833298a022c3a
Host: my2can.com
```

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
