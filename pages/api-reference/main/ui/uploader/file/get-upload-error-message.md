---
title: Получить текст ошибки загрузки PHP File::getUploadErrorMessage
description: Метод File::getUploadErrorMessage возвращает текст ошибки по коду, с которым PHP принял файл.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getUploadErrorMessage` возвращает текст ошибки по коду из ключа `error` массива `$_FILES`. Текст — на языке текущего сайта.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function getUploadErrorMessage($error)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| error\* | `int` | Задает код ошибки — одну из констант PHP `UPLOAD_ERR_*` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку с текстом ошибки. Для неизвестного кода и для `UPLOAD_ERR_OK` он возвращает строку `Unknown uploading error [<код>]`.

## Особенности

- Сначала сравните код с `UPLOAD_ERR_OK`. Метод не различает успешную загрузку и неизвестную ошибку.
- Тексты лежат в языковом файле класса `Uploader`. Если PHP еще не загрузил этот класс, метод возвращает `null`. Создайте объект `Uploader` или загрузите класс функцией `class_exists`, как в примере.
- Для неизвестного кода метод подставляет значение в текст без экранирования. Приводите код из запроса к целому числу.

## Примеры

**Пример.** Код загружает языковые тексты и выводит сообщения для двух кодов:

```php
<?php
use Bitrix\Main\UI\Uploader\File;
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Вместе с классом загружаются тексты ошибок
class_exists(Uploader::class);

echo File::getUploadErrorMessage(UPLOAD_ERR_PARTIAL), PHP_EOL;
echo File::getUploadErrorMessage(99);
```

На сайте с русским языком код выведет:

```text
Загружаемый файл был получен только частично.
Unknown uploading error [99]
```

## Смотрите также

- [File::checkFile](check-file.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
