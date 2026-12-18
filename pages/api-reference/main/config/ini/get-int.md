---
title: Получить числовое значение директивы Ini::getInt
description: Метод Ini::getInt читает директиву php.ini и возвращает целое число. Размер с суффиксом K, M или G метод переводит в байты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Ini::getInt` читает текущее значение директивы `php.ini` и возвращает его как целое число. Размер вида `128M` метод возвращает в байтах по тем же правилам, что и [unformatInt](unformat-int.md).

Сигнатура метода в классе `Bitrix\Main\Config\Ini`:

```php
public static function getInt(string $param): int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| param\* | `string` | Задает имя директивы, например `memory_limit` или `upload_max_filesize` |

## Возвращаемое значение

Метод возвращает целое число. Суффиксы `K`, `M` и `G` в любом регистре метод переводит в килобайты, мегабайты и гигабайты по 1024. Значение `-1` метод возвращает как `-1`. Для директивы, которой нет в PHP, метод возвращает `0`.

## Примеры

**Пример.** Код читает предел памяти и предел размера загружаемого файла в байтах:

```php
<?php
use Bitrix\Main\Config\Ini;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo ini_get('upload_max_filesize') . ' = ' . Ini::getInt('upload_max_filesize') . "\n";
echo ini_get('memory_limit') . ' = ' . Ini::getInt('memory_limit') . "\n";
```

Вывод зависит от настроек PHP. Для `upload_max_filesize = 1024M` и `memory_limit = 512M` код выведет:

```text
1024M = 1073741824
512M = 536870912
```

## Смотрите также

- [Ini::unformatInt](unformat-int.md)
- [Ini::getBool](get-bool.md)
