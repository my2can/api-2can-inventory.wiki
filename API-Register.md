Registering new client database. Admin password is sent to defined email on registration.

* [Back API Introdution](Home)
* :new: [Check EMAIL](#check-email)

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
Content-Type: application/json
{
	"email": "example12@gmail.com",
	"subdomain": "example2",
	"phone": "example2",
	"username": "example2",
	"config": 4,
	"locale": "en_US",
	"currency_code": "RUB",
	"timezone": "Europe/Amsterdam",
	"device": {
		"name": "NEW DEVICE",
		"device_model": "SUNMI11",
		"device_model": "BEST MODEL",
		"storage_id": 1,
		"device_id": "SUPER ID",
		"is_available": 1		
	}
}
```
### Example Result
```JSON
{
  "status": "success",
  "data": {
    "keys": {
      "PUBLIC_KEY": "9452a073ebdfd26dadd95cc861a35833",
      "PRIVATE_KEY": "f0406fb58162d6d4b1f9f5a8e2cecd8e",
      "spd_id": 0
    },
    "user": {
      "email": "example12@gmail.com",
      "username": "example2"
    },
    "device": {
      "PUBLIC_KEY": "60983ec6e5510f583fdac824905625de",
      "PRIVATE_KEY": "eb789d3af2f70458111d6d1bf8bc40ec",
      "spd_id": 1
    },
    "url": "http:\/\/example12.my2can.com"
  },
  "base_id": 40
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

## Check EMAIL

### Resource URL
`https://my2can.com/api/v1_register.json?action=checkEmail&locale=en_US`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**email**|yes|varchar(50)|

### Example Request
```
POST https://my2can.com/api/v1_register.json?action=checkEmail&locale=en_US HTTP/1.1
Content-Type: application/json

{"email": "test@gmail.com"}
```

### Example Result
```JSON
{
  "status": "success",
  "data": "test@gmail.com"
}
```

### Error codes
Code|Description
----|----
'13001'|This email is already used
'13002'|Invalid email format test@gmail.com22
'99003'|equired parameter was not given email

####Example error response
```JSON
{
    "errors": [
    {
      "code": "13001",
      "message": "This email is already used"
    }
  ],
  "status": "fail",
  "message": "This email is already used"
}
```