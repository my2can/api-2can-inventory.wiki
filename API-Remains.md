* [Back API Introdution](Home)
* [GET remains by id](#remains-by-id)
* [GET list remains by store](#list-remains-by-store)
* [Remains operations](#remains-operations)
* [GET list remains by product ids](#list-remains-by-product-ids)

## Remains by id
### Resource URL
`https://my2can.com/api/v1_remains.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**id**|yes|int(10)|identifier remains. Primary key.

### Example Request
```
GET /api/v1_remains.json/19 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "model": [
                  {
        "id": 1782,
        "msus_id": 1782,
        "sabor_kid": 4,
        "spz_sid": 1,
        "snon_id": 366,
        "kont": "2bdee6f35daec36e739f65b42e3caf6e",
        "cena": 10,
        "sgo_id": 1,
        "seizm_id": 101,
        "nskod": "4000000003663",
        "dtz": "2016-12-28",
        "timz": "10:46:07",
        "ost": 1,
        "naim": "Тест учетной цены",
        "chert": "",
        "art": "",
        "cenao": 20,
        "cenao2": 0,
        "cenao3": 0,
        "cenao4": 0,
        "cenao5": 0,
        "nomnsk": "4000000003663",
        "type": 1,
        "seizm_did": 0,
        "kdseiz": 0,
        "stnds": 0,
        "foto": "",
        "cont_naim": null,
        "params_list": "Фиксированная цена продажи 25.3",
        "fsprice": 25.3,
        "kneiz": "ШТ",
        "pneiz": "ШТУКА",
        "neizm": "ШТ",
        "kneizd": null,
        "pneizd": null,
        "neizmd": null,
        "npdp": "МАЛИБУ",
        "knm": "RUB",
        "norg": "OOO \"ВЕКТОР\"",
        "uname": "Неизвестный поставщик",
        "external_id": "4"
      }
        ]
    }
}
```

## List remains by store
### Resource URL
`https://my2can.com/api/v1_remains.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**storage_id**|no|int(10)|identifier store. If storage_id = null get list remains in all stores.
**product_id**|no|int(10)|identifier product. If product_id = null get list remains in all products.
**type**|no|int(10)|identifier product Type. If type = null get list remains in all product types. Possible see **[Product types](API-Product#product-types)**
**page**|no|int(10)|default = 0. Page.
**count**|no|int(10)|default = 1000. Count models in page. Limit max *1000 models* in one request!

### Example Request
```
GET /api/v1_remains.json?storage_id=1&page=2&count=2&type=1,2 HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```
### Example Result
```JSON
{
    "status": "success",
    "data": {
        "collection": [
            {
        "id": 16,
        "remains_id": 16,
        "sabor_kid": 3,
        "store_id": 1,
        "product_id": 770,
        "container": "539d7f75cc33599789b7cce0b60f3755",
        "price_p": 192.05,
        "currency_id": 1,
        "measureId": 101,
        "remains_barcode": "4605894002114",
        "date": "2016-01-21",
        "time": "16:30:45",
        "balance": 0,
        "name": "АСД-Ф2 100МЛ АНТИСЕПТИК АРМАВИР",
        "vendor": "АСД",
        "sku": "30725",
        "price": 342.1625,
        "price2": 0,
        "price3": 0,
        "price4": 0,
        "price5": 0,
        "barcode": "4605894002114",
        "type": 1,
        "measurePID": 0,
        "measureFactor": 0,
        "stnds": 0,
        "picture": "https://sklimages.s3.amazonaws.com/1027/56827f2f6666a.jpg",
        "cont_naim": null,
        "params_list": null,
        "measure_short_name": "ШТ",
        "measure_full_name": "ШТУКА",
        "measure_name": "ШТ",
        "kneizd": null,
        "pneizd": null,
        "neizmd": null,
        "store_name_full": "Основной склад",
        "currency_code": "RUB",
        "company_name": "Василий Дирижаблев",
        "company_name_official": "вфывфыв",
        "offerId": "3",
        "category_name": "no Category",
        "timestamp": 1453372245
      }
        ],
        "total": 21,
        "count": 2
    }
}
```

### Error codes
Code|Description
----|----
'03003'|No such nomenclature
'10010'|Store with such ID does not exist

####Example error response
```JSON
{
  "errors": [
    {
      "code": "10010",
      "message": "Склад с таким ID не существует"
    }
  ],
  "status": "error",
  "message": "Склад с таким ID не существует"
}
```


## Remains operations
Entry of goods to the store, sales, moving, write down, editing etc.
### Resource URL
`https://my2can.com/api/v1_remains.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**autoprihod**|no|int(10)|default = 1. Attribute for automatic entry of goods (0 – no automatic entry of goods, 1 – automatic entry of goods on), i.e. in case of withdrawal operation is performed without goods in stock, the automatic entry of goods will be performed and then they will be written off.
**db_id**|no|int(10)|default = 0. Contractor or store ID (depends on operation, store ID is used for move operation, (https://gist.github.com/stepun/cebc30d6c9bea65f3ec4#list-store), contractor ID for other operations (https://gist.github.com/stepun/019ccab787d745abecbf#list-company))
**mz_id**|yes|int(10)|default = 0. Order ID (ID is set here, ) (тут устанавливается [ID заказа] (https://gist.github.com/stepun/f4806e451c38c9d79c71#list-orders), if selected item is linked to the order, otherwise 0).
**sabor_kid**|yes|int(10)|default = 0. [Contractor ID](https://gist.github.com/stepun/019ccab787d745abecbf#list-company).
**sabor_rid**|yes|int(10)|default = 1. Resident ID (by default - your business ID from company reference book).
**storage_id**|yes|int(10)|default - 0. Store (shop) ID, to (from) which goods are received (withdrawn).
**operation_id**|yes|int(10)|default - 10. [Operation ID](https://gist.github.com/stepun/1bafa9dd3ab9f100e74d#list-operations).
**svop_pu**|yes|int(10)|default - 1. Operation attribute (1 – arrival (entry of goods, return of goods, correction), 2 – withdrawal (sale, write-off).
**svop_pvp**|yes|int(10)|default - 1. Multi-operation attribute (for correction = 0, for movement = 2, for all other operations = 1)
[**goods**](#goods-parameters)|no|array|default - null. Array of goods included in transaction.

### Goods parameters
Name|Require|Type|Description
----|----|----|----
**mz_id**|no|int(10)|default - 0. Order ID. If = 0 – addition of new order, if not 0 - modification.
**document_number**|no|varchar(10)|default - 0. Document number. By default - same as transaction ID.
**document_date**|no|date|default - now. Document date
**sabor_kid**|no|int(10)|default - 0. [Item contractor ID](https://gist.github.com/stepun/019ccab787d745abecbf#list-company) - supplier.
**product_id**|yes|int(10)|default - 0. [Product nomenclature ID](https://gist.github.com/stepun/ec390d0d9004923dae32#list-product)
**measureId**|yes|int(10)|default - 0. [Measuring unit ID](https://gist.github.com/stepun/5965bb9d6c94071a1194#list-measure)
**price_p**|no|double|default - 0. Purchase price (valuation price).
**price**|no|double|default - 0. Selling price.
**container**|no|varchar(32)|default - null. [Container ID](https://gist.github.com/stepun/d294d595dfed3b791e56#list-remains-by-store)
**count**|no|double|default - 0. . Number of items (services) in selected measuring units.
**remains_id**|no|int(10)|default - null. [Stock ID](https://gist.github.com/stepun/d294d595dfed3b791e56#list-remains-by-store)
**remains_barcode**|no|varchar(15)|default - null. Barcode in EAN13 format
**properties**|no|array|default - null. Properties array {0:{value_id:935, level_id:2}} where value_id is property ID value for [data:collection:id], level_id – level ID for properties tree [data:collection:level_id](https://gist.github.com/stepun/abc58553c1a7c98640dd#list-groups)

### Example Request for [snc-sdk-php](https://github.com/stepun/snc-sdk-php)
```PHP
/**
 * Операция "прием" (operation_id == 1 && svop_pu == 1 && svop_pvp == 1) остатков на "Основной склад" (storage_id == 1)
 * от поставщика "СтройТехИнвестЭлектрик" (db_id == 26 && sabor_kid == 26)
 * На склад нашей организации (sabor_rid == 1)
 * товарные позиции:
 * Сапоги резиновые (prosuct_id == 317) 10 пар(meashureId == 106) в размерах: 
 * 37(value_id == 576) - 1 пара, 
 * 38(value_id == 577) - 2 пары, 
 * 39(value_id == 578) - 2 пары, 
 * 40(value_id == 579) - 3 пары,
 * 41(value_id == 580) - 2 пары 
 * Байка красная (prosuct_id == 276) 3 штуки(meashureId == 101) в размерах: 
 * S(value_id == 225) - 1шт, 
 * XS(value_id == 226) - 2шт.
 */
$client = new SyncSnc();
$params = [
    'autoprihod'    => 0,
    'mz_id'         => 0,
    'db_id'         => 26,
    'sabor_kid'     => 26,
    'sabor_rid'     => 1,
    'storage_id '   => 1,
    'operation_id'  => 1,
    'svop_pu'       => 1,
    'svop_pvp'      => 1,
    'goods'         => [
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 1,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 576, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 2,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 577, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 2,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 578, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 3,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 579, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 2,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 580, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 276,
            'measureId'     => 101,
            'price_p'       => 780,
            'price'         => 1230,
            'count'         => 1,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 225, 'level_id' => 2]],
        ],
        [
            'mz_id'         => 0,
            'document_number' => '',
            'document_date' => '28.08.2015',
            'product_id'    => 276,
            'measureId'     => 101,
            'price_p'       => 780,
            'price'         => 1230,
            'count'         => 2,
            'remains_barcode'=>'',
            'properties'    => [['value_id' => 226, 'level_id' => 2]],
        ],
    ],
];
$response = $client->getClient()->postApi('v1_remains.json', null, null, $params);
```

## List remains by product ids
Release v0106
### Resource URL
`https://my2can.com/api/v1_remains.json`
### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**action**|yes|int(10)|identifier action. Must be byProductIds.
**ids**|yes|int(10)|identifier products.
**storage_id**|no|int(10)|identifier store.
**locale**|no|String(5)|Locale.

### Example Request
```
GET /api/v1_remains.json?action=byProductIds&ids=71,72&locale=en_US HTTP/1.1
Host: my2can.com
token: e1ec049b388fbc7f2f9dca44dcbfde06
Cache-Control: no-cache
```