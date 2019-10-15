* [Back API Introdution](Home)
* [PUT activation device](#device-activation)
* [GET device by DeviceID](#device-by-device-id)
* [GET list device](#list-device)
* [UPDATE Device](#update-device)
* [Device re-activation](#reactivation-device)
* [Creating new device](#new-device)
* [GET device by spd_id](#get-device-by-spd-id)

## New device
New device activation

### Resource URL 
`https://my2can.com/api/v1_device.json`

### Parameters

Name|Require|Type|Description
----|----|----|----
**device_address**|no|varchar(200)|Device address.

### Example Request
```
POST /api/v1_device.json/?action=activation HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```

### Example Result
```JSON
{
  "status": "success",
  "data":{
    "model":{
      "device_model": "",
      "device_address": "Адрес",
      "id": 60,
      "storage_id": 0,
      "name": "Название",
      "device_id": "",
      "is_available": 1,
      "isDel": 0,
      "date": "2018-04-18",
      "time": "14:47:30",
      "timestamp": 1524044850,
      "activation_code": "1SDPUON9"
    }
  },
  "base_id": 3,
  "spd_id": 0
}
```

## Device re-activation
Device re-activation.
### Resource URL 
`https://my2can.com/api/v1_device.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**SpdID**|yes|int(10)|identifier device.

### Example Request
```
PUT /api/v1_device.json/35?action=reactivation HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```

### Example Result
```JSON
{
  "status": "success",
  "data":{
    "model":{
      "device_model": "",
      "id": 35,
      "storage_id": 0,
      "name": "dev2",
      "device_id": "wwwqqq111",
      "is_available": 0,
      "isDel": 0,
      "date": "2018-04-18",
      "time": "14:31:30",
      "timestamp": 1524043890,
      "activation_code": "5N9062H6"
  }
},
"base_id": 3,
"spd_id": 0
}
```


## Device activation
Device activation.
### Resource URL 
`https://my2can.com/api/v1_auth.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `No`

### Parameters
Name|Require|Type|Description
----|----|----|----
**activation_code**|yes|char(8)|Device activation code
**device_id**|yes|varchar(100)|External device ID
device_model|no|text|Device description
device_address|no|varchar(200)|Point of sale address (available starting with v.1.0.0)

### Example Request
```
PUT /api/v1_auth.json/FC5N46C8?action=device HTTP/1.1
Host: my2can.com
Cache-Control: no-cache
```
### Example Result
```JSON
{
  "PRIVATE_KEY": "5fab17617909231a9484b388bca27e90",
  "PUBLIC_KEY": "b0cf9325515e1617b91a9e9eee5683f9"
}
```
### Error codes
Code|Description
----|----
'01003'|Activation code not found
'01004'|Activation code is already used
'99003'|Mandatory parameter ‘device_id’ was not translated


## Device by device id
### Resource URL
`https://my2can.com/api/v1_device.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**DeviceID**|yes|int(10)|identifier device.

### Example Request
```
GET /api/v1_device.json/445D-123-FG2 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
  "status": "success",
  "data": {
    "model": {
      "id": 1,
      "storage_id": 5,
      "name": "Касса Сколково",
      "device_id": "445D-123-FG2",
      "device_model": "Sumsung G10",
      "device_address": "Андропова, 49", (Доступно с версии 1.0.0)
      "is_available": 1,
      "isDel": 0,
      "date": "2017-02-03",
      "time": "10:59:31",
      "timestamp": 1486097971
    }
  }
}
```

## List device
### Resource URL
`https://my2can.com/api/v1_device.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!
**timestamp**|no|int|default = 0. List of devices modified from set date (>=).

### Example Request
```
GET /api/v1_device.json?page=0&count=100&timestamp=1486097971 HTTP/1.1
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
        "id": 1,
        "storage_id": 5,
        "name": "Касса Сколково",
        "device_id": "445D-123-FG2",
        "device_model": "Sumsung G10",
        "device_address": "Андропова, 49", (Доступно с версии 1.0.0)
        "is_available": 1,
        "isDel": 0,
        "date": "2017-02-03",
        "time": "10:59:31",
        "timestamp": 1486097971
      }
    ],
    "total": 1,
    "count": 1
  }
}
```

## Update device
### Resource URL
`https://my2can.com/api/v1_device.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|no|int(10)|default = null. Store&Cash device identifier.
**name**|no|varchar(50)|default = null. Device name (semantics).
**device_id**|**yes**|varchar(50)|default = null. Device unique ID (serial number).
**device_model**|no|text|default = null. Device model (description).
**is_available**|no|int(1)|default = null.  Device availability for 2can Register apps.
**storage_id**|no|int(10)|default = 0. Store ID for store, to which the device is linked.
**device_address**|no|varchar(200)|default = null. Point of sale address. (Available starting with v.1.0.0)

### Example Request
```
PUT /api/v1_device.json/445D-123-FG2 HTTP/1.1
Host: my2can.com
token: 61e76bf664a0597144194eeee660cdc9
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

name=test&device_model=test&is_available=1&storage_id=1&device_address=Andropova
```

### Example Result
```JSON
{
    "status": "success",
    "data": "Затронуто строк 1"
}
```

## GET device by spd id
GET device description by spd_id

### Resource URL
`https://my2can.com/api/v1_device.json/<spd_id>?action=bySpdId`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`
