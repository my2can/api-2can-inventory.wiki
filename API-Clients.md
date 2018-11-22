* [Back API Introdution](8c09fa528356c4de8fb8)
* [GET clients history](#history-by-id)
* [GET list clients](#list-company)
* [ADD client](#add-client)
* [UPDATE client](#update-client)
* [UPDATE client discount](#update-discount)

## History by id
Получение истории транзакций по клиенту.
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Идентификатор клиента. Primary key.
**action**|yes|varchar|default = null. Функция history.

### Example Request
```
GET /api/v1_clients.json/1?action=history HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded
```

## List clients
Получение списка клиентов. Если передать параметр timestamp то получим список пользователей измененных(добавленных) с момента времени переданного в timestamp. Максимально передается 1000 записей.
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**timestamp**|no|int(10)|default = 0. Получить данные с данной даты (Time Stamp формат - количество миллисекунд с 1 января 1970 года. Необходим для получения обновленных данных).
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_clients.json?page=0&count=2&timestamp=1474247810 HTTP/1.1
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
**company_name**|yes|varchar(200)|default = null. ФИО клиента.
**company_address**|no|varchar(200)|default = null. Почтовый адрес клиента.
**description**|no|text|default = null. Client description.
**discount**|no|int|default = 0. Персональная скидка клиента от 0 до 99.
**phone**|yes|varchar(20)|default = null. Мобильный телефон клиента.
**city**|no|varchar(18)|default = null. City or any locality.
**external_id**|no|varchar(100)|default = null. External ID.
**email**|no|varchar(100)|default = null. Email клиента.

### Example Request
```
POST /api/v1_clients.json HTTP/1.1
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
            "id": 25,
            "phone": "2456",
            "description": "Прочее",
            "external_id": "25",
            "discount": 12,
            "email": "test@test.com",
            "birthday": null,
            "date": "2017-11-07",
            "time": "14:38:15",
            "isDel": 0,
            "card_loyalty": null,
            "company_type_id": 1,
            "company_name": "Федор Тяпкин",
            "company_address": "РФ Москва",
            "timestamp": 1510043895        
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
**id**|yes|int(10)|default = null. Идентификатор клиента. Primary key.
**company_name**|yes|varchar(200)|default = null. ФИО клиента.
**company_address**|no|varchar(200)|default = null. Почтовый адрес клиента.
**description**|no|text|default = null. Описание.
**discount**|no|varchar(15)|default = null. Персональная скидка клиента от 0 до 99.
**phone**|yes|varchar(20)|default = null. Мобильный клиента.
**external_id**|no|varchar(100)|default = null. External ID.

### Example Request
```
PUT /api/v1_clients.json/26 HTTP/1.1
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
Обновить персональную скидку клиента
### Resource URL
`https://my2can.com/api/v1_clients.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Идентификатор клиента. Primary key.
**discount**|no|varchar(15)|default = null. Персональная скидка клиента от 0 до 99.

### Example Request
```
PUT /api/v1_clients.json/26?action=setDiscount HTTP/1.1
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