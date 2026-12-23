---
title: Получить каталог кеша Toolbar::getCachePath
description: Метод Toolbar::getCachePath возвращает каталог, в котором класс хранит кеш панелей свернутых слайдеров одного пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getCachePath` возвращает каталог кеша пользователя. В этом каталоге класс хранит кеш всех панелей пользователя. Чтобы сбросить их кеш одним вызовом, передайте каталог в метод [Cache::cleanDir](../../data/cache/clean-dir.md).

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public static function getCachePath(int $userId): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя |

## Возвращаемое значение

Метод возвращает строку `/bx/main/sidepanel/toolbar/<идентификатор пользователя>/`. Это путь относительно корня кеша, а не сайта.

## Особенности

Метод подставляет `userId` без изменений. В отличие от метода [get](get.md), он не заменяет значение `0` идентификатором текущего пользователя.

## Примеры

**Пример.** Код выводит каталог кеша пользователя и сбрасывает кеш всех его панелей. Код не меняет записи в базе данных:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\SidePanel\Toolbar;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cachePath = Toolbar::getCachePath(1);
echo $cachePath;

Cache::createInstance()->cleanDir($cachePath);
```

Код выведет `/bx/main/sidepanel/toolbar/1/`.

## Смотрите также

- [Toolbar::getCacheId](get-cache-id.md)
- [Cache::cleanDir](../../data/cache/clean-dir.md)
