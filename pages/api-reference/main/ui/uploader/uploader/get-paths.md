---
title: Получить пути к файлу на диске Uploader::getPaths
description: Статический метод Uploader::getPaths находит файл на диске сайта и возвращает полный путь к нему и ссылку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Uploader::getPaths` находит файл на диске сайта и возвращает полный путь и ссылку на него.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public static function getPaths($tmpName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tmpName\* | `string` | Путь к файлу: от временного каталога загрузки, от корня сайта или полный путь внутри корня сайта |

## Возвращаемое значение

Метод возвращает `false`, если файл не найден или лежит вне корня сайта и временного каталога загрузки. Для найденного файла метод возвращает массив:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `tmp_name` | `string` | Полный путь к файлу на диске |
| `tmp_url` | `string` | Ссылка на файл |

## Особенности

Метод не проверяет, вправе ли пользователь читать файл. Не передавайте в него путь из запроса без проверки.

## Примеры

**Пример.** Код получает ссылку на файл в корне сайта и проверяет файл, которого нет:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$paths = Uploader::getPaths('/index.php');
echo $paths['tmp_url'] . PHP_EOL;

var_dump(Uploader::getPaths('/demo-missing-file.txt'));
```

Код выведет `/index.php` и `bool(false)`.

## Смотрите также

- [Uploader::checkPost](check-post.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
