# API 2can inventory

The REST APIs provide programmatic access to read and write your StorenCash data. The REST API identifies Store&Cash users using access token responses are available in JSON! 
The lifetime of the token - **60 minutes**

Response format: **json, xml, phps(serialized)**

Example integrated API in PHP: https://github.com/stepun/snc-sdk-php

N|API|Description
----|----|----
01|[API Auth](API-Auth)|Authorization API
02|[API Register](API-Register)|Register new client base
03|[API Product](API-Product)|Работа с номенклатурой
04|[API Groups](API-Groups)|Справочник групп номеклатуры
05|[API Remains](API-Remains)|Остатки
06|[API Measure](API-Measure)|Справочник единиц измерений
07|[API Operations](API-Operations)|Справочник операций
08|[API Stores](API-Stores)|Справочник складов, магазинов
09|[API Organization](API-Organization)|Справочник контрагентов
10|[API Transactions](API-Transactions)|Операции по складам. Получение операций за период, детализация транзакций.
11|[API Orders](API-Orders)|Заказы. создание заказа и получение информации о заказе, изменение статуса заказа.
12|[API Transaction By Product](Set-transaction-by-Product)|Проводка операции по номенклатуре.
13|[API Staff](API-Staff)|Операции с сотрудниками.
14|[API Setting](API-Setting)|Настройки организации.
15|[API Currency](API-Currency)|Валюты и страны
16|[API Device](API-Device)|Устройства (кассы)
17|[API Payments]()|Взаиморасчеты
18|[API Kit]()|Комплекты
19|[API Params](API-Params)|Параметры номенклатуры
20|[API Clients](API-Clients)|Клиенты
21|[API Payment Types](API-Payment-Types)|Типы платежей :new:
22|[API Email Send](API-email-send)|Отправка писем на произвольный email :new:
