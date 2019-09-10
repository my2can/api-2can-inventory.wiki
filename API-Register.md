Registering new client database. Admin password is sent to defined email on registration.

* [Back API Introdution](Home)

### Resource URL 
`https://my2can.com/api/v1_register.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `No`

### Parameters
Name|Require|Type|Description
----|----|----|----
**email**|yes|varchar(40)|Email
**subdomain**|yes|varchar(100)|Client account subdomain
**c_code**|yes|varchar(2)|Country code (RU)
username|no|varchar(100)|Username
phone|no|varchar(100)|User phone number
config|no|varchar(100)|(Default 1)Configuration database number
locale|no|varchar(100)|(Default ru_RU) UI language. Locale available list (ru_RU, en_US)
[currency_code](82c16b812c224c43a827ff383b090586)|no|varchar(100)|(Default RUB (Russian ruble)) Currency code in international format
timezone|no|varchar(100)|Timezone

### Example Request
```
POST /api/v1_register.json HTTP/1.1
Host: my2can.com
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

email=example2%40gmail.com&subdomain=example2&phone=example2&username=example2&config=1&locale=en_US&currency_code=RUB&timezone=Europe%2FAmsterdam
```
### Example Result
```JSON
{
  "status": "success",
  "data": {
    "keys": {
      "PUBLIC_KEY": "3467ae6780bd2b428dfbe8b8ae1dde82",
      "PRIVATE_KEY": "0310cce550584e90d2102f11f3da1113"
    },
    "user": {
      "email": "example2@gmail.com",
      "username": "example2"
    },
    "url": "http://example2.my2can.com"
  }
}
```

### Error codes
Code|Description
----|----
'02001'|Sent parameters have incorrect format
'02002'|Database is not created
'02003'|User is not registered
'02004'|Keys are not registered
'13001'|This email is already registered in the system

####Example error response
```JSON
{
  "errors": [
    {
      "code": "13001",
      "message": "Такой email уже зарегистрирован в системе"
    }
  ],
  "status": "error",
  "message": "Такой email уже зарегистрирован в системе!"
}
```