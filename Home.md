# API 2can inventory

The REST APIs provide programmatic access to read and write your StorenCash data. The REST API identifies Store&Cash users using access token responses are available in JSON! 
The lifetime of the token - **60 minutes**

Response format: **json, xml, phps(serialized)**

Example integrated API in PHP: https://github.com/stepun/snc-sdk-php

N|API|Description
----|----|----
01|[API Auth](6b0291d7efa50a0e73ff)|Authorization API
02|[API Register](73684ef3c46847243e72a1a1c8aacc43)|Register new client base
03|[API Product](ec390d0d9004923dae32)|Работа с номенклатурой
04|[API Groups](abc58553c1a7c98640dd)|Справочник групп номеклатуры
05|[API Remains](d294d595dfed3b791e56)|Остатки
06|[API Measure](5965bb9d6c94071a1194)|Справочник единиц измерений
07|[API Operations](1bafa9dd3ab9f100e74d)|Справочник операций
08|[API Stores](cebc30d6c9bea65f3ec4)|Справочник складов, магазинов
09|[API Organization](019ccab787d745abecbf)|Справочник контрагентов
10|[API Transactions](c85795fc0f93c87e4acf)|Операции по складам. Получение операций за период, детализация транзакций.
11|[API Orders](f4806e451c38c9d79c71)|Заказы. создание заказа и получение информации о заказе, изменение статуса заказа.
12|[API Transaction By Product](0bdedf0a1ec27ba0cbae765287aaa226)|Проводка операции по номенклатуре.
13|[API Staff](62770ed5af08d869ebb5a262055fba53)|Операции с сотрудниками.
14|[API Setting](7afe76f92bba25ec4837731cd1ea8afc)|Настройки организации.
15|[API Currency](82c16b812c224c43a827ff383b090586)|Валюты и страны
16|[API Device](36dd7fbc6aef1dda6b804fd2d2f770dd)|Устройства (кассы)
17|[API Payments]()|Взаиморасчеты
18|[API Kit]()|Комплекты
19|[API Params](55e81ab99e71519e41af64408faada3c)|Параметры номенклатуры
20|[API Clients](a3e958f1374c85c323c12f792a7364d9)|Клиенты
21|[API Payment Types](8772ff8db2341a28974557000a014835)|Типы платежей :new:
22|[API Email Send](73f2301aeeb57a4fd07c1266184193f0)|Отправка писем на произвольный email :new:
