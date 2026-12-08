---
title: Создать успешный ответ AjaxJson::createSuccess
description: Метод AjaxJson::createSuccess создает JSON-ответ со статусом success, переданными данными и пустым списком ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AjaxJson::createSuccess` создает ответ со статусом `success`. Данные попадают в ключ `data`, список `errors` остается пустым.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\AjaxJson`:

```php
final public static function createSuccess($data = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| data | `mixed` | Задает данные ответа — массив, скалярное значение или объект. По умолчанию — `null` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `AjaxJson`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Метод [Web\Json::encode](../../../web/json/encode.md) не смог закодировать данные, например строку с некорректным UTF-8. Сообщение начинается с `JSON error:` |

## Особенности

Метод объявлен `final` и создает объект класса `AjaxJson`, даже если его вызвать у наследника. Результат такой же, как у вызова `new AjaxJson($data)`.

Если действие контроллера возвращает массив, ядро само создает ответ со статусом `success`. Метод `createSuccess` нужен, когда действие должно вернуть объект ответа, например чтобы добавить заголовок методом [HttpResponse::addHeader](../../../http-response/add-header.md).

## Примеры

**Пример.** Код создает успешный ответ с данными единицы измерения:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = AjaxJson::createSuccess([
    'code' => 'kg',
    'title' => 'Kilogram',
]);

echo $response->getContent();
```

Код выведет `{"status":"success","data":{"code":"kg","title":"Kilogram"},"errors":[]}`.

## Смотрите также

- [AjaxJson::createError](create-error.md)
- [AjaxJson::createDenied](create-denied.md)
