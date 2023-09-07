* [Back API Introdution](Home)
* [GET product by ID](#product-by-id)
* [GET list product](#list-product)
* [ADD Product](#add-product)
* [ADD List Product](#add-list-product)
* [UPDATE Product](#update-product)
* [DELETE Product](#delete-product)
* [GET discount](#get-discount)
* [GET discount contractor](#get-discount-contractor)
* 🆕 [GET advance payment](#get-advance-payment)
* [POST store prices](#post-store-prices)
* 🆕 [POST Images](#post-images)

## Product by id
### Resource URL
`https://my2can.com/api/v1_product.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters

Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|identifier product. Primary key.

### Example Request
```
GET /api/v1_product.json/1 HTTP/1.1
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
            "id": 22,
            "barcode": "",
            "sku": "ad101",
            "vendor": "adidas",
            "price_p": 100,
            "price": 110,
            "measureId": "101",
            "measurePID": "125",
            "measureFactor": 10,
            "name": "Худи112",
            "external_id": "2D0021",
            "date": "2015-05-14",
            "time": "",
            "picture": "https://***.s3.amazonaws.com/***.jpg",
            "s3_key": "***.jpg",
            "measure_short_name": "ШТ",
            "measure_full_name": "ШТУКА",
            "groups": {
                "2": "933",
                "4": "922"
            }
        }
    }
}
```

## Product types
ID|Description
----|----
1|Goods.
2|Services
3|Discount
4|Kit
5|Excise product


## List product
### Resource URL
`https://my2can.com/api/v1_product.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**type**|no|int(10)|identifier product Type. If type = null get list remains in all product types. Possible **[Product types](API-Product#product-types)**
**ids**|no|int(10)|identifier product list.
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!
**date**|no|date(Y-m-d)|default = 0. Change the date. (2016-01-01)
**storage_id**|no|int(10)|default = null. Storage identifier for requesting price set for the selected storage(price_sp)
**timestamp**|no|int(10)|default = null. Optional parameter. The UTC timestamp for receiving updated (deleted isDel = 1) data from the specified time.

### Example Request
```
GET /api/v1_product.json?page=0&limit=100&date=2016-05-06&type=1,2 HTTP/1.1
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
                "id": 858,
                "barcode": "4603586008529",
                "sku": "104293",
                "vendor": "АВЗ",
                "price_p": 25.1,
                "price": 38.905,
                "price2": 0,
                "price3": 0,
                "price4": 0,
                "price5": 0,
                "measureId": 101,
                "measurePID": "125",
                "measureFactor": 10,
                "name": "СЕРА АВЗ МЕДИЦИНСКАЯ 2,5Г",
                "external_id": "104293",
                "date": "2016-05-06",
                "time": "12:09:34",
                "isDel": 0,
                "type": 1,
                "picture": "",
                "s3_key": "",
                "group_id": 19,
                "category": "КОРМ ДЛЯ СОБАК КОНСЕРВЫ",
                "level": "Категории",
                "zu": 0,
                "groups": {
                    "2": "19"
                }
            },
            {
                "id": 15,
                "barcode": "",
                "sku": "ad1",
                "vendor": "adidas",
                "price_p": 100,
                "price": 10,
                "measureId": "101",
                "measurePID": "125",
                "measureFactor": 10,
                "name": "трусы",
                "external_id": 15,
                "date": "2015-04-14",
                "time": "",
                "is_del": "0",
                "picture": "https://***.s3.amazonaws.com/***.jpg",
                "s3_key": "***.jpg",
                "groups": {
                    "2": "927",
                    "4": "922"
                }
            }
        ],
        "total": 22,
        "count": 2
    }
}
```


## Add product
### Resource URL
`https://my2can.com/api/v1_product.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**sku**|no|varchar(50)|default = null. sku product.
**vendor**|no|varchar(50)|default = null. vendor product.
**name**|no|varchar(50)|default = null. name product.
**measureId**|yes|int(10)|default = null.  Measure identifier.
**measurePID**|yes|int(10)|default = null.  Additional unit of measure.
**measureFactor**|yes|int(10)|default = null. Quantity in terms of the basic unit of measure.
**price**|no|double|default = 0. Recommendet selling price.
**price_p**|no|double|default = 0. Purchase price.
**picture**|no|varchar(255)|default = null. URL picture. Picture moved to Amazone S3 stream service.
**external_id**|no|varchar(100)|default = null. External identificator product. ID product in yous system.
**barcode**|no|String|default - '' Nomenclature barcode
**stnds**|no|Int(2)|default - 0 VAT value for the nomenclature
**category_name**|no|String(80)| Category name, creates new in root if no such name exists 
**groups**|no|Array()|default = null. Categories an Properties related with product.
**sppr_id**|no|Int(10)|default - 1. PPR.
**store_prices**|no|Array()|default = null. Array of values "store_prices": {"1": 10, "2": 20} where "1": 10 is the store ID - 10 is the sale price in this warehouse
**store_discount_prices**|no|Array()|default = null. Array of values "store_discount_prices": {"1": 9, "2": 19} where "1": 9 is the warehouse ID - 9 is the sale price at a discount in this warehouse
**type**|no|Int|default = 1. Types product 1 - instock, 2 - services, 4 - Compositions, 8 - Digital product.
**stock_control**|no|Int|default = 0. 
**digital_urls**|no|Array()|default = null. Must be filled in for digital product only (type = 8).


### Example Request
```
POST /api/v1_product.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/json

{
  "name": "Product{{document}}",
  "measureId": 101,
  "measurePID": 125,
  "measureFactor": 10,
  "sku": "skuProduct{{document}}",
  "vendor": "Adidas",
  "price": 25,
  "price_p": 10,
  "picture": "https://www.gstatic.com/webp/gallery/1.jpg",
  "external_id": "3D28F{{document}}",
  "barcode": "123",
  "stnds": 20,
  "category_name": "Shoes",
  "groups": null,
  "sppr_id": 1,
  "store_prices": {"1": 25, "2": 27.5},
  "store_discount_prices": {"1": 25, "2": 26},
  "type": 1,
  "stock_control": 1,
  "digital_urls": [
    {
      "url": "https://www.gstatic.com/webp/gallery/2.jpg",
      "name": "file1",
      "size": "86.2kb"
    },
    {
      "url": "https://www.gstatic.com/webp/gallery/3.jpg",
      "name": "file2",
      "size": "297kb"
    }
  ]
}
```


### Example Result
```JSON
{
  "status": "success",
  "data": {
    "id": 5,
    "date": "2023-09-07",
    "time": "08:23:09",
    "timestamp": 1694089389
  },
  "base_id": 6608,
  "spd_id": 0
}
```

## Add list product
### Resource URL
`https://my2can.com/api/v1_product.json?action=list`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**products**|yes|array|List of sent product nomenclature
**properties**|no|array|List of parameters with values

### List products
Name|Require|Type|Description
----|----|----|----
**sku**|no|varchar(50)|default = null. sku product.
**vendor**|no|varchar(50)|default = null. vendor product.
**name**|no|varchar(50)|default = null. name product.
**measureId**|yes|int(10)|default = null.  Measure identifier.
**measurePID**|yes|int(10)|default = null.  Additional unit of measure.
**measureFactor**|yes|int(10)|default = null. Quantity in terms of the basic unit of measure.
**price**|no|double|default = 0. Recommendet selling price.
**price_p**|no|double|default = 0. Purchase price.
**picture**|no|varchar(255)|default = null. URL picture. Picture moved to Amazone S3 stream service.
**external_id**|no|varchar(100)|default = null. External identificator product. ID product in yous system.
**barcode**|no|String|default - '' Nomenclature barcode
**stnds**|no|Int(2)|default - 0 VAT value for the nomenclature
**category_name**|no|String(80)| Category name, creates new in root if no such name exists, levels can be described using colon ":", if such branch did not exist, a new branch is created, .
**uparams**|no|varchar(500)|default - null. List of accounting parameters, separated by colon ":". Example: ‘Serial number:Best before date’
**params**|no|varchar(500)|default - null. List of non-accounting parameters, separated by colon, parameter values are translated using delimiter  "=>". Example: 'Color=>blue:Weight=>100g'
**property**|no|varchar(200)|default - null. Nomenclature properties, available properties and their values must be translated in properties array.
**sppr_id**|no|Int(10)|default - 1. PPR.
**store_prices**|no|Array()|default = null. Array of values "store_prices": {"1": 10, "2": 20} where "1": 10 is the store ID - 10 is the sale price in this warehouse
**store_discount_prices**|no|Array()|default = null. Array of values "store_discount_prices": {"1": 9, "2": 19} where "1": 9 is the warehouse ID - 9 is the sale price at a discount in this warehouse
**type**|no|Int|default = 1. Types product 1 - instock, 2 - services, 4 - Compositions, 8 - Digital product.
**stock_control**|no|Int|default = 0. 
**digital_urls**|no|Array()|default = null. Must be filled in for digital product only (type = 8).

### List properties
Name|Require|Type|Description
----|----|----|----
**name**|yes|varchar(80)|Property name
**values**|yes|varchar(500)|Property values, separated by colon ":"

### Example Request
```
POST /api/v1_product.json?action=list HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/x-www-form-urlencoded

products=[{"name":"test product1","price": 123.12,"measureId":102}]
```

### Error codes
Code|Description
----|----
'03001'|List of nomenclature has not been translated or data format does not match the description
'03002'|No property "%s" found in the list

####Example error response
```JSON
{
    "errors": [
    {
      "code": "03001",
      "message": "List of products is not transmitted, or data format does not match the description."
    }
  ],
  "status": "fail",
  "message": "List of products is not transmitted, or data format does not match the description."
}
```


## Update product
### Resource URL
`https://my2can.com/api/v1_product.json`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|default = null. Store&Cash Product identifier.
**sku**|no|varchar(50)|default = null. sku product.
**vendor**|no|varchar(50)|default = null. vendor product.
**name**|no|varchar(50)|default = null. name product.
**measureId**|yes|int(10)|default = null.  Measure identifier.
**measurePID**|yes|int(10)|default = null.  Additional unit of measure.
**measureFactor**|yes|int(10)|default = null. Quantity in terms of the basic unit of measure.
**price**|no|double|default = 0. Recommendet selling price.
**price_p**|no|double|default = 0. Purchase price.
**picture**|no|varchar(255)|default = null. URL picture. Picture moved to Amazone S3 stream service.
**external_id**|no|varchar(100)|default = null. External identificator product. ID product in yous system.
**barcode**|no|String|default - '' Nomenclature barcode
**stnds**|no|Int(2)|default - 0 VAT value for the nomenclature
**category_name**|no|String(80)| Category name, creates new in root if no such name exists
**groups**|no|Array()|default = null. Categories an Properties related with product. Example: {"2":"927","4":"922"} where 2 or 4 = [handbook=>levels=>id](abc58553c1a7c98640dd#list-groups) and 927 or 922 = [groups=>collection=>id](abc58553c1a7c98640dd#list-groups)
**sppr_id**|no|Int(10)|default - 1. PPR.
**store_prices**|no|Array()|default = null. Array of values "store_prices": {"1": 10, "2": 20} where "1": 10 is the store ID - 10 is the sale price in this warehouse
**store_discount_prices**|no|Array()|default = null. Array of values "store_discount_prices": {"1": 9, "2": 19} where "1": 9 is the warehouse ID - 9 is the sale price at a discount in this warehouse

### Example Request
```
PUT /api/v1_product.json/22 HTTP/1.1
Host: my2can.com
token: 61e76bf664a0597144194eeee660cdc9
Accept: application/json
Content-Type: application/json

{
  "name": "ddttt1234",
  "measureId": 101,
  "measurePID": 125,
  "measureFactor": 10,
  "store_prices": {"1": 111, "2": 200},
  "store_discount_prices": {"1": 91, "2": 19}
}
```

### Example Request for [snc-sdk-php](https://github.com/stepun/snc-sdk-php)
```PHP
$client = new SyncSnc();
$params = [
    'vendor' => 'adidas',
    'sku'    => 'ad101',
    'name'   => 'Худи',
    'measureId' => 102,
    'price'  => 100,
    'price_p' => 130,
    'picture' => 'https://sklimages.s3.amazonaws.com/good.png',
    'groups' => [2 => 927, 4 => 927],
    'external_id' => '2D0021',
    'barcode' => '7100000000148',
    'stnds'   => 5,
    'sppr_id'   => 1
];
$response = $client->getClient()->putApi('v1_product.json/22', null, null, $params);
```

### Example Result
```JSON
{
    "status": "success",
    "data": {
        "id": 22
    }
}
```

## Delete product
### Resource URL
`https://my2can.com/api/v1_product.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|identifier product ID

### Example Request
```
DELETE /api/v1_product.json/1 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
    "status": "success",
        "data": {
           "message": "ID:1 deleted"
        }
}
```

## Get discount
Getting ID for client discount. In case there is no discount on the server, a new one will be created.
### Resource URL
`https://my2can.com/api/v1_product.json?action=getDiscount`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Example Request
```
GET /api/v1_product.json?action=getDiscount HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
```

### Example Result
```JSON
{
  "status": "success",
  "data":{
    "discount": 1
  },
  "base_id": 3
}
```

## Get contractor discount 
Getting ID for contractor discount. In case there is no discount on the server, a new one will be created.
### Resource URL
`https://my2can.com/api/v1_product.json?action=getDiscountContractor`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Example Request
```
GET /api/v1_product.json?action=getDiscountContractor HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
```

### Example Result
```JSON
{
  "status": "success",
  "data":{
    "discount": 421
  },
  "base_id": 3
}
```

## Get advance payment
Getting ID for advance payment. In case there is no advance payment on the server, a new one will be created.
### Resource URL
`https://my2can.com/api/v1_product.json?action=getAdvancePayment`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Example Request
```
GET /api/v1_product.json?action=getAdvancePayment HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
```

### Example Result
```JSON
{
  "status": "success",
  "data":{
    "ADVANCE_PAYMENT": 3
  },
  "base_id": 3
}
```

## Post store prices
Update prices by store.
### Resource URL
`https://my2can.com/api/v1_product.json?action=setStorePrice`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Example Request
```
POST /api/v1_product.json?action=setStorePrice HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: application/json

{"goods":[{"product_id":"409","storage_id":"33","price_sp":120},{"product_id":"409","storage_id":"34","price_sp":100},{"product_id":"409","storage_id":"1","price_sp":366},{"product_id":"410","storage_id":"33","price_sp":170},{"product_id":"410","storage_id":"34","price_sp":150},{"product_id":"410","storage_id":"1","price_sp":186},{"product_id":"411","storage_id":"33","price_sp":220},{"product_id":"411","storage_id":"34","price_sp":200},{"product_id":"411","storage_id":"1","price_sp":306}]}
```

### Example Result
```JSON
{
  "status": "success",
  "data": 0,
  "base_id": 1,
  "spd_id": 7
}
```

## Post Images
Upload image product to server
### Resource URL
`https://my2can.com/api/v1_image.json`

### Example Request
```
POST /api/v1_image.json HTTP/1.1
Host: my2can.com
token: 15da7169ee5272b97692ff680cab97f5
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=X-INSOMNIA-BOUNDARY

--X-INSOMNIA-BOUNDARY
Content-Disposition: form-data; name="photo"; filename="1px.jpg"
Content-Type: image/jpeg
DATA
--X-INSOMNIA-BOUNDARY
Content-Disposition: form-data; name="product_id"
135790
--X-INSOMNIA-BOUNDARY--
```

### Parameters
Name|Require|Type|Description
----|----|----|----
**product_id**|yes|int(10)|identifier product ID
**photo**|yes|int(10)|Data image

### Example Result
```JSON
{
  "status": "success",
  "data": {
    "photo": {
      "name": "8.jpg",
      "type": "image\/jpeg",
      "tmp_name": "\/tmp\/phpXUnzv1",
      "error": 0,
      "size": 19801
    },
    "foto": "https:\/\/lexunsklimages.s3.amazonaws.com\/unknown_user\/5da8725719f25.jpg",
    "s3_key": "unknown_user\/5da8725719f25.jpg"
  },
  "base_id": 3,
  "spd_id": 3
}
```