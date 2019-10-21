* [Back API Introdution](Home)

## Upload image for product
### Resource URL
`https://my2can.com/api/v1_image.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**product_id**|yes|int(10)|identifier product.
**photo**|yes|binary|data source photo.


### Example Request
```
POST /api/v1_image.json/1 HTTP/1.1
Host: my2can.com
Content-Type: multipart/form-data; boundary=X-INSOMNIA-BOUNDARY
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache

```
