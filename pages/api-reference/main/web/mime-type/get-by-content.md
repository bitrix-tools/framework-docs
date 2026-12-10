---
title: Определить MIME-тип по содержимому строки MimeType::getByContent
description: Метод MimeType::getByContent определяет MIME-тип данных в строке через расширение PHP fileinfo.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getByContent` определяет MIME-тип данных, которые уже загружены в строку. Метод передает строку в `finfo::buffer` с флагом `FILEINFO_MIME_TYPE`. Метод подходит для файлов, полученных по сети или из базы данных, когда файла на диске нет.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getByContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string` | Задает содержимое файла |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает MIME-тип строкой, например `image/png` или `text/plain`. Если `finfo` не определил тип, метод возвращает `application/octet-stream`.

## Примеры

**Пример.** Код скачивает файл через `HttpClient` и проверяет, что получено изображение:

```php
<?php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$content = (new HttpClient())->get('https://example.com/logo.png');

if ($content !== false && MimeType::isImage(MimeType::getByContent($content)))
{
    echo 'Получено изображение';
}
else
{
    echo 'Не изображение';
}
```

Если по ссылке находится PNG, код выведет `Получено изображение`. Тип определяется по содержимому, а не по заголовку `Content-Type` ответа.

## Смотрите также

- [MimeType::getByFilePath](get-by-file-path.md)
- [MimeType::getFromBase64](get-from-base64.md)
- [HttpClient::get](../http-client/get.md)
