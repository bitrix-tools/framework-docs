---
title: Найти ошибку по коду Errorable::getErrorByCode
description: Метод Errorable::getErrorByCode возвращает ошибку объекта с заданным кодом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Errorable::getErrorByCode` возвращает ошибку объекта с заданным кодом. Так вызывающий код проверяет, была ли конкретная ошибка, без перебора всего списка.

Сигнатура метода в интерфейсе `Bitrix\Main\Errorable`:

```php
public function getErrorByCode($code);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `int`, `string` | Задает код ошибки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Error](../error/index.md). Классы ядра, которые реализуют интерфейс, передают поиск в [ErrorCollection::getErrorByCode](../error-collection/get-error-by-code.md). Они возвращают первую ошибку с таким кодом или `null`, если ее нет. Метод `ErrorCollection::getErrorByCode` сравнивает коды строго, поэтому `'10'` и `10` — разные коды.

## Примеры

**Пример.** Функция проверяет, есть ли у объекта с интерфейсом `Errorable` ошибка с заданным кодом. Код передает в нее фильтр [Csrf](../engine/action-filter/csrf/index.md) после проверки запроса без токена:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Csrf;
use Bitrix\Main\Errorable;
use Bitrix\Main\Event;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function hasError(Errorable $source, string $code): bool
{
    return $source->getErrorByCode($code) !== null;
}

$filter = new Csrf(returnNew: false);
$filter->onBeforeAction(new Event('main', 'OnDemoCheck'));

var_dump(hasError($filter, Csrf::ERROR_INVALID_CSRF));
var_dump(hasError($filter, 'UNIT_CODE_EMPTY'));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Errorable::getErrors](get-errors.md)
- [ErrorableImplementation::getErrorByCode](../errorable-implementation/get-error-by-code.md)
- [Error::getCode](../error/get-code.md)
