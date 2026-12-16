---
title: Получить обработчик по имени класса Manager::getHandlerByClassName
description: Статический метод Manager::getHandlerByClassName возвращает объект обработчика геолокации по имени его класса или null, если такого обработчика в списке нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getHandlerByClassName` возвращает объект обработчика геолокации по имени класса. Метод ищет обработчик в том же списке, который возвращает [getHandlers](get-handlers.md).

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getHandlerByClassName($className)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| className\* | `string` | Имя класса обработчика в том виде, в котором оно служит ключом в [getHandlers](get-handlers.md). У встроенных обработчиков имя начинается с обратного слеша, например `\Bitrix\Main\Service\GeoIp\GeoIP2` |

## Возвращаемое значение

Метод возвращает объект-наследник [Base](../base/index.md) или `null`, если обработчика с таким ключом в списке нет.

## Особенности

- Метод сравнивает имя класса с ключом списка без преобразований. Имя встроенного обработчика без начального обратного слеша не совпадет с ключом, и метод вернет `null`.
- Метод возвращает обработчик независимо от активности и установки. Обработчик участвует в опросе [getDataResult](get-data-result.md), только если `isActive` и `isInstalled` возвращают `true`.

## Примеры

**Пример.** Код получает обработчик GeoIP2 по имени класса с начальным обратным слешем и без него:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\GeoIP2');

if ($handler !== null)
{
    echo $handler->getTitle() . ', активен: ' . ($handler->isActive() ? 'да' : 'нет') . "\n";
}

var_dump(Manager::getHandlerByClassName('Bitrix\Main\Service\GeoIp\GeoIP2'));
```

На установке, где GeoIP2 активен, код выведет:

```text
GeoIP2, активен: да
NULL
```

## Смотрите также

- [Manager::getHandlers](get-handlers.md)
