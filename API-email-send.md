# API Sending to specicfied email
* [Back API Introdution](Home)

Sending to specicfied email
### Resource URL
`https://my2can.com/api/v1_emailsend.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**template**|yes|varchar(255)|Letter template.
**body**|yes|varchar(255)|Letter body.
**subject**|yes|varchar(255)|Letter topic.
**link**|yes|varchar(255)|Letter link.
**email**|yes|varchar(255)|Recipient email.

### Example Request
```
POST /api/v1_emailsend.json HTTP/1.1
token: 050603d3386ce979372833298a022c3a
Content-Length: 69
Host: my2can.com
Content-Type: application/x-www-form-urlencoded

email=stepun%40gmail.com&subject=123&body=123&template=check&link=asd
```