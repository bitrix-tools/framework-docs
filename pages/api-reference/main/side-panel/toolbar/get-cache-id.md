---
title: Получить идентификатор кеша Toolbar::getCacheId
description: Метод Toolbar::getCacheId возвращает идентификатор кеша панели свернутых слайдеров по префиксу, контексту и пользователю.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getCacheId` собирает идентификатор кеша для класса [Cache](../../data/cache/index.md). Чтобы сбросить кеш, метод не нужен — вызовите [clearCache](clear-cache.md).

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public static function getCacheId(string $prefix, string $context, int $userId): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| prefix\* | `string` | Задает вид данных. Класс использует `toolbar` для панели и `items` для элементов |
| context\* | `string` | Задает контекст панели |
| userId\* | `int` | Задает идентификатор пользователя |

## Возвращаемое значение

Метод возвращает строку `<префикс>_<идентификатор пользователя>_<хеш контекста>`. Хеш — это `md5` от контекста в нижнем регистре.

## Особенности

Метод подставляет `userId` без изменений. В отличие от метода [get](get.md), он не заменяет значение `0` идентификатором текущего пользователя.

## Примеры

**Пример.** Код сравнивает идентификаторы для контекстов, которые различаются только регистром, и выводит начало идентификатора:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cacheId = Toolbar::getCacheId('items', 'demo_api_units', 15);

var_dump($cacheId === Toolbar::getCacheId('items', 'Demo_API_Units', 15));
echo substr($cacheId, 0, 9);
```

Код выведет:

```text
bool(true)
items_15_
```

## Смотрите также

- [Toolbar::getCachePath](get-cache-path.md)
- [Toolbar::clearCache](clear-cache.md)
