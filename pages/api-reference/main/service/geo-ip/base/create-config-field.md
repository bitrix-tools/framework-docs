---
title: Собрать настройки из формы Base::createConfigField
description: Метод Base::createConfigField собирает настройки обработчика геолокации из значений формы. Форма в административном разделе сохраняет результат в поле CONFIG записи HandlerTable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::createConfigField` собирает настройки обработчика из значений отправленной формы. Форма настроек в административном разделе вызывает метод при сохранении и записывает результат в поле `CONFIG` записи [HandlerTable](../handler-table/index.md#fields).

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function createConfigField(array $postFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| postFields\* | `array` | Значения отправленной формы. Форма передает весь массив `$_POST`, в нем есть и общие поля формы, например `SORT` и `CLASS_NAME` |

## Возвращаемое значение

Метод возвращает массив настроек для поля `CONFIG`. Базовый класс возвращает пустой массив.

| Обработчик | Ключи массива |
| --- | --- |
| `GeoIP2` | `TYPE` — по умолчанию `city`, `FILE` — по умолчанию `''` |
| `MaxMind` | `SERVICE` — по умолчанию `GeoIP2City`, `USER_ID` и `LICENSE_KEY` — по умолчанию `''` |
| `SypexGeo` | `KEY` — по умолчанию `''` |
| `Extension` | Метод не переопределен, массив пустой |

## Особенности

Форма сохраняет массив без проверки. Если настройка должна быть в определенном формате, проверьте или приведите значение в своей реализации метода.

Сохраненные настройки обработчик получает в защищенном свойстве `$config`, его заполняет конструктор из поля `CONFIG`. Ключи массива — те, которые вернул этот метод.

## Примеры

**Пример.** Код передает обработчику `GeoIP2` значения формы и выводит массив настроек:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\GeoIP2');

$config = $handler?->createConfigField([
    'TYPE' => 'country',
    'FILE' => '/var/lib/geo/GeoLite2-Country.mmdb',
    'SORT' => 100,
]);

print_r($config);
```

Метод оставил только свои ключи, поле `SORT` в настройки не попало. Код выведет:

```text
Array
(
    [TYPE] => country
    [FILE] => /var/lib/geo/GeoLite2-Country.mmdb
)
```

## Смотрите также

- [Base::getConfigForAdmin](get-config-for-admin.md)
- [HandlerTable](../handler-table/index.md)
