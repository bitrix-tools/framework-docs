---
title: MimeType — определение MIME-типа файла
description: Класс Bitrix\Main\Web\MimeType определяет MIME-тип по расширению, имени, содержимому файла или строке base64, подбирает расширение по типу, проверяет формат типа, приводит его к стандартному виду и проверяет, относится ли он к изображениям.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `MimeType` нужен, когда для файла требуется MIME-тип, например для заголовка `Content-Type`, проверки загруженного файла или выбора обработчика. Тип можно определить по расширению из встроенного списка, по содержимому через расширение PHP `fileinfo` или по первым байтам данных в base64.

Класс объявлен как `final`, все методы статические, объект создавать не нужно.

Класс `CFile` старого ядра использует методы `normalize`, `getByFileExtension` и `isImage`. Метод `CFile::NormalizeContentType` устарел и вызывает [MimeType::normalize](normalize.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getMimeTypeList](get-mime-type-list.md) | Возвращает встроенный список соответствий расширений и MIME-типов | |
| [getExtensionByMimeType](get-extension-by-mime-type.md) | Возвращает расширение файла для MIME-типа | |
| [getByFileExtension](get-by-file-extension.md) | Возвращает MIME-тип по расширению файла | |
| [getByFilename](get-by-filename.md) | Возвращает MIME-тип по расширению из имени файла | |
| [getByFilePath](get-by-file-path.md) | Определяет MIME-тип по содержимому файла на диске | |
| [getByContent](get-by-content.md) | Определяет MIME-тип по содержимому строки | |
| [isImage](is-image.md) | Проверяет, относится ли MIME-тип к изображениям | |
| [normalize](normalize.md) | Приводит MIME-тип к стандартному виду без атрибутов | |
| [isValid](is-valid.md) | Проверяет, что строка записана в формате MIME-типа | |
| [getFromBase64](get-from-base64.md) | Определяет MIME-тип по первым байтам данных в base64 | |

## Смотрите также

- [HttpHeaders::getContentType](../http-headers/get-content-type.md)
