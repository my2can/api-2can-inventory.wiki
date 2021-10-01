* [Back API Introdution](Home)
* [GET measure by ID](#measure-by-id)
* [GET list measure](#list-measure)
* [ADD measure](#add-measure)
* [UPDATE measue](#update-measure)
* :new: [DELETE measue](#delete-measure)

## Measure by id
### Resource URL
`https://my2can.com/api/v1_measure.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Identifier measure. Primary key.

### Example Request
```
GET /api/v1_measure.json/101 HTTP/1.1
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
        "model": {
        "localization_key_short_name": "MEASURES_PCS_SHORT",
        "localization_key_full_name": "MEASURES_PCS_FULL",
        "fraction_digits_number": 3,
        "id": 101,
        "measure_short_name": "ШТ",
        "measure_full_name": "ШТУКА",
        "date": "2021-10-01",
        "time": "17:48:21",
        "fiscal_value": 0,
        "fiscal_descr": "",
        "fiscal_print": "шт. или ед.",
        "timestamp": 1633099701
        }
    }
}
```

## List measure
### Resource URL
`https://my2can.com/api/v1_measure.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_measure.json?page=0&count=2 HTTP/1.1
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
        "localization_key_short_name": "MEASURES_PCS_SHORT",
        "localization_key_full_name": "MEASURES_PCS_FULL",
        "fraction_digits_number": 3,
        "id": 101,
        "measure_short_name": "ШТ",
        "measure_full_name": "ШТУКА",
        "date": "2021-10-01",
        "time": "17:48:21",
        "fiscal_value": 0,
        "fiscal_descr": "",
        "fiscal_print": "шт. или ед.",
        "timestamp": 1633099701
      },
      {
        "localization_key_short_name": "MEASURES_METER_SHORT",
        "localization_key_full_name": "MEASURES_METER_FULL",
        "fraction_digits_number": 3,
        "id": 201,
        "measure_short_name": "М",
        "measure_full_name": "МЕТР",
        "date": "2021-10-01",
        "time": "17:48:21",
        "fiscal_value": 22,
        "fiscal_descr": "Метр",
        "fiscal_print": "м",
        "timestamp": 1633099701
      }
        ],
        "total": 61,
        "count": 2
    }
}
```

## Add measure
### Resource URL
`https://my2can.com/api/v1_measure.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**measure_short_name**|no|varchar(3)|default = null. measure short name.
**measure_full_name**|no|varchar(15)|default = null. measure full name.

### Example Request
```
POST /api/v1_measure.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

measure_full_name=%D0%A6%D0%B8%D1%81%D1%82%D0%B5%D1%80%D0%BD%D0%B0&measure_short_name=%D0%A6%D0%98%D0%A1
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 814
    }
}
```

## Update measure
### Resource URL
`https://my2can.com/api/v1_measure.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Store&Cash Measure identifier.
**measure_short_name**|no|varchar(3)|default = null. measure short name.
**measure_full_name**|no|varchar(15)|default = null. measure full name.
**localization_key_short_name**|no|varchar(40)|default = ''. Localization key for short name.
**localization_key_full_name**|no|varchar(40)|default = ''. Localization key for full name.
**fraction_digits_number**|no|int|default = 3. Number of decimal digits.

### Example Request
```
PUT /api/v1_measure.json/814 HTTP/1.1
Host: my2can.com
token: 61e76bf664a0597144194eeee660cdc9
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

measure_full_name=%D0%A6%D0%B8%D1%81%D1%82%D0%B5%D1%80%D0%BD%D1%8B&measure_short_name=%D0%A6%D0%A1
```

### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 814
    }
}
```

## DELETE measure
Removing measuring units. Measuring unit is checked in stock and product nomenclature, if all conditions are met – measuring unit is deleted, if not – a corresponding message is displayed. 

### Resource URL
`https://my2can.com/api/v1_measure.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|bigint(10)|default = null. ID for measuring unit that is being deleted.

### Example Request
```
DELETE /api/v1_measure.json/101 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
    "status": "success",
        "data": {
           "message": "ID:101 deleted"
        }
}
```

### Error codes
Code|Description
----|----
'06001'|No measuring unit with such ID
'06002'|Measuring unit with this ID is in the product nomenclature