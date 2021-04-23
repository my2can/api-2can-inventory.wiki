Posting operation by its nomenclature number with automatic creation of nomenclature in case of its absence. If operation is ‘withdraw’ and there’s no items in stock, the balance goes negative.
‘Return goods’ operation is performed using following parameters:
**document_number** |
**document_date** |
**document_time** |
**document_date_r** |
**document_number_r**
In case of partial return, ‘goods’ array is sent, containing product ID **product_id** and quantity **count**
* [Back API Introdution](Home)

### Resource URL
`https://my2can.com/api/v1_product.json?action=setTransaction`

### Resource Information
* Response formats `JSON`
* Requires authentication? `Yes`

### Parameters
Name|Require|Type|Description
----|----|----|----
**sabor_kid**|yes|int(10)|default = 0. [Contractor ID](https://gist.github.com/stepun/019ccab787d745abecbf#list-company).
**sabor_rid**|yes|int(10)|default = 1. Resident ID (by default - your company ID from companies reference book).
**storage_id**|yes|int(10)|default - 0. [Store  ID ](https://gist.github.com/stepun/cebc30d6c9bea65f3ec4#list-store) (shop ID), to which (from which) goods are received (withdrawn).
**operation_id**|yes|int(10)|НЕТ. [Operation ID](https://gist.github.com/stepun/1bafa9dd3ab9f100e74d#list-operations).
**document_number**|no|String(10)|default Document number, by default - put into transaction number.
**document_date**|no|Date(d.m.Y) or (YYYY-mm-dd)| Document date, by default set as current date. **If number and date of translated document match with ones already existing in the system, they will be added into an existing transaction!**
**document_number_r**|yes|String(10)|default Document number  for return of goods. It is obligatory for ‘exact return API’ operation
**document_date_r**|no|Date(d.m.Y) or (YYYY-mm-dd)| Date of document for return of goods. It is obligatory for ‘exact return API’ operation. 
**document_time**|no|String(10)|default (00:00:00) Document time.
**susers_id**|no|int(10)|Employee, performing the transaction. System admin (first registered user) is set as default
**email**|no|String(100)| Email for employee, performing the transaction. If no such email exists, a new email is created
**username**|no|String(40)| ИName and surname for employee, performing the transaction. Accounted only in tow with employee email.
**pay_type**|no|int(3)|default - 0 Payment type: 0 - cashless, 1 - cash, 2 - card
**device_id**|no|varchar(100)|default - null Unique Device ID (register, terminal, etc) 
**currency**|no|int(10)|default - 1 Unique currency ID in the system. Currency of transaction (operation).
**course**|no|double|defauly - 1. Current exchange rate for the currency. If not translated, then system uses exchange rate set in personal account.
**personal_id**|no|varchar(100)|defauly - NULL. Personal ID Staff.
**ext_data**|no|text|default - null json array with any set of data, e.g.: [{"transaction_id": 16334,"card_type":1, "card_number":****1212}]
**IDSDK**|no|varchar(100)|defauly - NULL. Ibox ID.
[**goods**](#goods-parameters)|no|array|default - null. Array of nomenclatures included in transaction. 

### Goods parameters
Name|Require|Type|Description
----|----|----|----
**product_id**|yes|int(10)|default - 0. [Product nomenclature ID](https://gist.github.com/stepun/ec390d0d9004923dae32#list-product)
**measureId**|yes|int(10)|default - 0. [Measurement unit ID](https://gist.github.com/stepun/5965bb9d6c94071a1194#list-measure)
**price_p**|no|double|default - 0. Purchase price (valuation price).
**container**|no|varchar(32)|default - "". Container ID, required for ‘return goods’ operation - direct marking for the item.
**price**|yes|double|default - 0. Selling price, with personal discount included (discount_item).
**price_d**|no|double|default - 0. Selling price, with personal discount not included  (discount_item).
**discount_item**|no|double|default - 0. Personal discount for single item, in sales currency units (discount_item).
**count**|yes|double|default - 0. Number of items (services) in specified measurement units.
**remains_barcode**|no|String(15)|default - '' Container barcode
**stnds**|no|Int(2)|default - 0 VAT rate
**sumnds**|no|double|default - 0 VAT sum
:new:**tax_type**|no|Int(2)|default - 1 Include Tax in item price, 2 - Add Tax to item price (version 4.0)
**properties**|no|array|default - null. Properties array ```{0:{value_id:935, level_id:2}}``` where value_id is an ID for property [data:collection:id](https://gist.github.com/stepun/abc58553c1a7c98640dd#list-groups), level_id - is a level ID for property tree [data:collection:level_id](https://gist.github.com/stepun/abc58553c1a7c98640dd#list-groups)
**sppr_id**|no|Int(10)|default - 1. PPR.

### Example Request
### Example Request for [snc-sdk-php](https://github.com/stepun/snc-sdk-php)
```PHP
/**
 * Операция "продажа" (operation_id == 3) остатков на "Основной склад" (storage_id == 1)
 */
$client = new SyncSnc();
$params = [
    'sabor_kid'     => 26,
    'sabor_rid'     => 1,
    'storage_id '   => 1,
    'operation_id'  => 1,
    'document_number' => '',
    'document_date' => '28.11.2015',
    'device_id' => 'DR5000',
    'ext_data' => json_encode(["card_type" => "Visa"])
    'goods'         => [
        [
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 1,
            'remains_barcode'       => '7100000000147',
            'stnds'         => 10,
            'properties'    => [['value_id' => 576, 'level_id' => 2]],
        ],
        [
            'product_id'    => 317,
            'measureId'     => 106,
            'price_p'       => 350,
            'price'         => 520,
            'count'         => 2,
            'remains_barcode'       => '7100000000148',
            'stnds'         => 10,
            'properties'    => [['value_id' => 577, 'level_id' => 2]],
        ],
    ],
];
$response = $client->getClient()->postApi('v1_product.json?action=setTransaction', null, null, $params);
```

### Example Result
```JSON
{
    "status": "success",
    "data": {
        "transaction_id": 22
    }
}
```

### Error codes
Code|Description
----|----
'10000'|Unknown operation
'10001'|Return operation for this transaction is already complete
'10002'|Transaction with such number is not found
'10003'|Error deleting transaction
'10004'|Request for the list of transactions is empty
'10005'|Error creating transaction
'10006'|List of transaction arguments has not been translated
'10007'|Wrong or incorrect JSON
'10008'|Store ID can not be empty
'10009'|Goods array for the operation has not been translated 
'10010'|Store with this ID does not exist
'10011'|Nomenclature ID can not be empty
'10012'|Nomenclature with such ID does not exist
'10013'|Translated measurement unit does not match with nomenclature
'10014'|Measuring unit with such ID does not exist
'10015'|Selling price must contain figures only
'10016'|Purchase price must contain figures only
'10017'|Number of items must contain figures only
'10018'|Operation with such ID does not exist

####Example error response
```JSON
{
  "errors": [{
      "code": "10010",
      "message": "Склад с таким ID не существует"
    }],
  "status": "error",
  "message": "Склад с таким ID не существует"
}
```