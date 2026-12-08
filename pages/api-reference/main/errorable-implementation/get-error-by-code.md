---
title: Найти ошибку по коду ErrorableImplementation::getErrorByCode
description: Метод ErrorableImplementation::getErrorByCode возвращает первую ошибку с заданным кодом из свойства errorCollection или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ErrorableImplementation::getErrorByCode` реализует метод [Errorable::getErrorByCode](../errorable/get-error-by-code.md). Он передает поиск в [ErrorCollection::getErrorByCode](../error-collection/get-error-by-code.md) коллекции из свойства `$errorCollection`.

Сигнатура метода в трейте `Bitrix\Main\ErrorableImplementation`:

```php
public function getErrorByCode($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `int`, `string` | Задает код ошибки. Метод сравнивает коды строго, поэтому `'10'` и `10` — разные коды |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает первую ошибку [Error](../error/index.md) с заданным кодом. Если такой ошибки нет или свойство не содержит объект [ErrorCollection](../error-collection/index.md), метод возвращает `null`.

## Примеры

**Пример.** Код ищет ошибку по строковому и по числовому коду. Класс добавляет ошибку с числовым кодом `404`, поэтому строка `'404'` ее не находит:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;
use Bitrix\Main\Errorable;
use Bitrix\Main\ErrorableImplementation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitLoader implements Errorable
{
    use ErrorableImplementation;

    public function __construct()
    {
        $this->errorCollection = new ErrorCollection([
            new Error('Unit not found', 404),
        ]);
    }
}

$loader = new DemoUnitLoader();

var_dump($loader->getErrorByCode('404'));
echo $loader->getErrorByCode(404)->getMessage();
```

Код выведет `NULL` и `Unit not found`.

## Смотрите также

- [ErrorableImplementation::getErrors](get-errors.md)
- [Error::getCode](../error/get-code.md)
