---
title: Проверить, что MIME-тип относится к изображениям MimeType::isImage
description: Метод MimeType::isImage проверяет, что MIME-тип имеет вид image/подтип. Атрибуты после точки с запятой не учитываются.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::isImage` проверяет, что MIME-тип относится к изображениям, то есть имеет вид `image/подтип`. Метод проверяет только строку типа, а не файл. Метод `CFile::IsImage` старого ядра вызывает `isImage`, если расширение файла есть в списке расширений изображений и передан MIME-тип.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function isImage($mime)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mime\* | `string` | Задает MIME-тип, например `image/jpeg` или `image/jpeg; charset=binary` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его, значение приводится к строке.

## Возвращаемое значение

Метод возвращает результат `preg_match`, а не `bool`. Если тип относится к изображениям, метод возвращает `1`, иначе `0`. Для проверки в условии этого достаточно. Для строгого сравнения приведите результат к `bool`.

## Особенности

Метод отбрасывает атрибуты после `;` и пробелы по краям. Регистр букв не учитывается, поэтому `IMAGE/PNG` тоже изображение.

Подтип может содержать только латинские буквы, цифры, точку и дефис. Тип `image/svg+xml` содержит `+`, поэтому метод вернет для него `0`.

## Примеры

**Пример.** Код проверяет три типа:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((bool)MimeType::isImage('image/jpeg; charset=binary'));
var_dump((bool)MimeType::isImage('image/svg+xml'));
var_dump((bool)MimeType::isImage('application/pdf'));
```

Код выведет `bool(true)`, `bool(false)` и `bool(false)`.

## Смотрите также

- [MimeType::getByFilePath](get-by-file-path.md)
- [MimeType::getByContent](get-by-content.md)
