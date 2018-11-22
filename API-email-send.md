# API Отправка писем на произвольный email
* [Back API Introdution](8c09fa528356c4de8fb8)

Отправка писем на произвольный email
### Resource URL
`https://my2can.com/api/v1_emailsend.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**template**|yes|varchar(255)|Шаблон письма.
**body**|yes|varchar(255)|Тело письма.
**subject**|yes|varchar(255)|Тема письма.
**link**|yes|varchar(255)|Ссылка письма.
**email**|yes|varchar(255)|Email адресата.

### Example Request
```
POST /api/v1_emailsend.json HTTP/1.1
token: 050603d3386ce979372833298a022c3a
Content-Length: 69
Host: my2can.com
Content-Type: application/x-www-form-urlencoded

email=stepun%40gmail.com&subject=123&body=123&template=check&link=asd
```