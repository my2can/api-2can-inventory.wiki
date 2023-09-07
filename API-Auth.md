Getting ticket for creation of token key to be included into all API requests. Token is inserted into request header and has 1 hour lifetime. Token key is made with md5 encryption of PRIVATE_KEY key and ticket key. 
Example in php: $token = md5($PRIVATE_KEY . $tiket); 

Device status is checked on translation of device_id if device does not exist, it is registered with **deny** status.

* [Back API Introdution](Home)

### Resource URL 
`https://my2can.com/api/v1_ticket.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `No`

### Parameters
Name|Require|Type|Description
----|----|----|----
**public_key**|yes|char(32)|Public Key
device_id|no|varchar(100)|External device ID
device_model|no|varchar(255)|Device description

### Example Request
```
PUT /api/v1_ticket.json/ca023c1c244e9bf85310460b96bd2aa8?locale=en_US HTTP/1.1
Host: my2can.com
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

device_id=DD221T78GGH
```
### Example Result
```JSON
{
  "status": "success",
  "data": {
    "ticket": "582efe9603f5e",
    "device_status": "deny"
  }
}
```
### Error codes
Code|Description
----|----
401|PRIVATE_KEY has not been created
'01001'|No existing user for requested PUBLIC_KEY

####Example error response
```JSON
{
  "status": "fail",
  "message": "There is no user with entered PUBLIC_KEY. Check the correct PUBLIC_KEY at \"Control panel - API Key\" page.",
  "errors": [
    {
      "code": "01001",
      "message": "There is no user with entered PUBLIC_KEY. Check the correct PUBLIC_KEY at \"Control panel - API Key\" page."
    }
  ],
  "base_id": null
}
```