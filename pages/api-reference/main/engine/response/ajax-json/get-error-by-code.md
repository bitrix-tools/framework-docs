---
title: Найти ошибку ответа по коду AjaxJson::getErrorByCode
description: Метод AjaxJson::getErrorByCode возвращает первую ошибку ответа с заданным кодом или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AjaxJson::getErrorByCode` возвращает первую ошибку ответа с заданным кодом. Метод передает поиск в [ErrorCollection::getErrorByCode](../../../error-collection/get-error-by-code.md). Метод входит в интерфейс `Bitrix\Main\Errorable`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\AjaxJson`:

```php
final public function getErrorByCode($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `int`, `string` | Задает код ошибки. Метод сравнивает коды строго, поэтому `'10'` и `10` — разные коды |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Error](../../../error/index.md) или `null`, если ошибки с таким кодом нет.

## Примеры

**Пример.** Код проверяет, есть ли в ответе ошибка пустого кода единицы измерения:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = AjaxJson::createError(new ErrorCollection([
    new Error('Unit code is required', 'UNIT_CODE_EMPTY'),
]));

$error = $response->getErrorByCode('UNIT_CODE_EMPTY');
echo $error === null ? 'No error' : $error->getMessage();
echo PHP_EOL;
var_dump($response->getErrorByCode('UNIT_SORT_INVALID'));
```

Код выведет:

```text
Unit code is required
NULL
```

## Смотрите также

- [AjaxJson::getErrors](get-errors.md)
- [ErrorCollection::getErrorByCode](../../../error-collection/get-error-by-code.md)
