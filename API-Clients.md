* [Back API Introdution](Home)
* [GET clients history](#history-by-id)
* [GET list clients](#list-clients)
* [ADD client](#add-client)
* [UPDATE client](#update-client)
* [UPDATE client discount](#update-discount)

## History by id
Getting transactions history for the client.
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Client ID. Primary key.
**action**|yes|varchar|default = null. History function.

### Example Request
```
GET /api/v1_clients.json/1?action=history&locale=en_US HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
```

## List clients
Getting the list of clients. If timestamp parameter is translated, we will receive the list of users, added or modified since the moment defined in timestamp. Maximum is 1000 entries.
### Resource URL
`https://my2can.com/api/v1_clients.json`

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
GET /api/v1_clients.json?page=0&count=2&timestamp=1474247810&locale=en_US HTTP/1.1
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
        "id": 24,
        "phone": "245",
        "description": "",
        "external_id": "24",
        "discount": 0,
        "email": "",
        "birthday": "0000-00-00",
        "date": "2017-11-07",
        "time": "14:15:07",
        "isDel": 0,
        "card_loyalty": null,
        "company_type_id": 1,
        "company_name": "Федор Тяпкин",
        "company_address": "",
        "vat_number": 191402487,
        "timestamp": 1510042507
      }
    ],
    "total": 1,
    "count": 1,
  }
}
```

## Add client
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**company_name**|yes|varchar(200)|default = null. Client name, surname.
**company_address**|no|varchar(200)|default = null. Client address.
**description**|no|text|default = null. Client description.
**discount**|no|int|default = 0. Client’s personal discount, from 0 to 99.
**phone**|yes|varchar(20)|default = null. Client’s cellphone number.
**city**|no|varchar(18)|default = null. City or any locality.
**external_id**|no|varchar(100)|default = null. External ID.
**email**|no|varchar(100)|default = null. Client’s email.
**vat_number**|yes|varchar(15)|default = null. Client VAT number.
**card_loyalty**|yes|varchar(22)|default = null. Buyer Loyalty Card.

### Example Request
```
POST {{URL}}/api/v1_clients.json?locale=en_US
Accept: application/json
Content-Type: application/json
token: {{token}}

{
  "company_name": "Client Name",
  "company_address": "Client address",
  "phone": "phone",
  "description": "description {{document}}",
  "discount": 10,
  "city": "Atlanta",
  "external_id": "EXT_ID",
  "email": "mail@gmail.com",
  "vat_number": "191402487",
  "card_loyalty": "333 111 222"
}

```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "model": {
      "id": 7,
      "phone": "1694092810",
      "description": "description",
      "external_id": "EXT1694092810",
      "discount": 10,
      "email": "1694092810@gmail.com",
      "birthday": null,
      "date": "2023-09-07",
      "time": "09:20:11",
      "isDel": 0,
      "card_loyalty": "333 111 222",
      "vat_number": "191402487",
      "kpp": "",
      "company_type_id": 1,
      "company_name": "ClientName1694092810",
      "company_address": "Client address 1694092810",
      "timestamp": 1694092811
    }
    }
}
```

## Update client
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Client ID. Primary key.
**company_name**|yes|varchar(200)|default = null. Client name, surname.
**company_address**|no|varchar(200)|default = null. Client address.
**description**|no|text|default = null. Description.
**discount**|no|varchar(15)|default = null. Client’s personal discount, from 0 to 99.
**phone**|yes|varchar(20)|default = null. Client’s cellphone number.
**external_id**|no|varchar(100)|default = null. External ID.
**vat_number**|no|varchar(15)|default = null. Company VAT number.

### Example Request
```
PUT /api/v1_clients.json/26?locale=en_US HTTP/1.1
Host: my2can.com
token: d033317e6a01108bb1e6053e368e9578
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded


```

### Example Result
```JSON
{
    "status": "success",
    "data": "Затронуто строк 1"
}
```

## Update discount
Refresh client's personal discount
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Client ID. Primary key.
**discount**|no|varchar(15)|default = null. Client’s personal discount, from 0 to 99.

### Example Request
```
PUT /api/v1_clients.json/26?action=setDiscount&locale=en_US HTTP/1.1
Host: my2can.com
token: d033317e6a01108bb1e6053e368e9578
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded


```

### Example Result
```JSON
{
    "status": "success",
    "data": "Затронуто строк 1"
}
```