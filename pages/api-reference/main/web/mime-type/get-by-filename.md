---
title: Получить MIME-тип по имени файла MimeType::getByFilename
description: Метод MimeType::getByFilename берет расширение из имени файла и возвращает MIME-тип из встроенного списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getByFilename` возвращает MIME-тип по расширению из имени файла. Метод выделяет расширение функцией `GetFileExtension` и передает его в [getByFileExtension](get-by-file-extension.md). Файл метод не открывает и не проверяет, существует ли он.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getByFilename($filename)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filename\* | `string` | Задает имя файла или путь к нему, например `report.pdf` или `/upload/report.pdf` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает MIME-тип строкой. Если у файла нет расширения или расширения нет в списке, метод возвращает `application/octet-stream`.

## Особенности

Расширением считается часть имени после последней точки. Для `archive.tar.gz` метод вернет тип расширения `gz` — `application/x-gzip`. Точки, пробелы и слеши в конце имени отбрасываются заранее, поэтому для `file.pdf.` метод вернет `application/pdf`.

Каталоги в пути не учитываются. Метод берет имя файла после последнего `/` или `\`.

Тип определяется только по имени. Файл `photo.jpg` с другим содержимым получит тип `image/jpeg`. Чтобы проверить содержимое, используйте [getByFilePath](get-by-file-path.md) или [getByContent](get-by-content.md).

## Примеры

**Пример.** Код выводит типы для двух имен файлов:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MimeType::getByFilename('/upload/docs/price.xls') . PHP_EOL;
echo MimeType::getByFilename('README');
```

Код выведет `application/vnd.ms-excel` и `application/octet-stream`.

## Смотрите также

- [MimeType::getByFileExtension](get-by-file-extension.md)
- [MimeType::getByFilePath](get-by-file-path.md)
