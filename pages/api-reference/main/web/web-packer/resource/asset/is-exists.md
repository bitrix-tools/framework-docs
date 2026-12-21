---
title: Проверить файл ресурса Asset::isExists
description: Статический метод Asset::isExists проверяет, есть ли файл по пути от корня сайта; для пустого пути возвращает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Asset::isExists` проверяет, что файл по пути есть.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public static function isExists($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь к файлу от корня сайта |

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `true` | Файл по пути есть |
| `false` | Файла нет или путь пустой |

## Особенности

- Путь считается от корня сайта: абсолютный путь файловой системы метод не принимает.
- Проверка файловая, без обращения к базе и без учета прав пользователя: метод смотрит, читается ли файл.
- Метод статический, поэтому вызывается и у наследника. У [LangAsset](../lang-asset/index.md) он переопределен и всегда возвращает `true`.
- Метод вызывают [setPath](set-path.md) и [getContent](get-content.md).

## Примеры

**Пример.** Код проверяет файл, которого нет, пустой путь и языковой ресурс:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\LangAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Asset::isExists('/bitrix/js/main/core/core.js'));
var_dump(Asset::isExists('/bitrix/js/main/core/core.css'));
var_dump(Asset::isExists(''));
var_dump(LangAsset::isExists('/local/nope.php'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
bool(true)
```

## Смотрите также

- [Asset::setPath](set-path.md)
- [LangAsset — языковой ресурс пакета](../lang-asset/index.md)
