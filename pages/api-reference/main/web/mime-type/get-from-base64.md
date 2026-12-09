---
title: Определить MIME-тип данных в base64 MimeType::getFromBase64
description: Метод MimeType::getFromBase64 декодирует строку base64 или data URI и определяет MIME-тип по первым байтам данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getFromBase64` определяет MIME-тип данных, закодированных в base64. Метод декодирует строку и сравнивает первые байты с начальными байтами известных форматов. Расширение PHP `fileinfo` метод не использует.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getFromBase64($base64String): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| base64String\* | `string` | Задает данные в base64. Можно передать data URI вида `data:image/png;base64,...` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает один из типов, перечисленных в таблице.

| Тип | Признак в начале данных |
| --- | --- |
| `image/png` | Байты `89 50 4E 47 0D 0A 1A 0A` |
| `image/jpeg` | Байты `FF D8 FF` |
| `image/gif` | Строка `GIF8` |
| `image/bmp` | Строка `BM` |
| `image/webp` | Строка `RIFF` и строка `WEBP` с девятого байта |
| `application/pdf` | Строка `%PDF` |
| `application/zip` | Байты `50 4B 03 04` |
| `audio/mpeg` | Тег `ID3` |
| `video/mp4` | Строка `ftyp` в начале данных или байты `00 00 00 18` перед ней |
| `application/octet-stream` | Формат не распознан или функция `base64_decode` вернула `false` |

## Особенности

Метод удаляет из начала строки префикс data URI до `;base64,` включительно. Префикс ищется с учетом регистра: `DATA:` метод не удалит. MIME-тип из префикса метод не использует, результат зависит только от данных.

Байты `50 4B 03 04` есть в начале любого ZIP-архива, поэтому для них метод всегда возвращает `application/zip`. Во встроенном списке для расширения `zip` указан тип `application/x-zip`, поэтому [getExtensionByMimeType](get-extension-by-mime-type.md) для результата `application/zip` вернет `null`.

Других признаков MP3 и MP4 метод не проверяет. Файл MP3 без тега `ID3` и файл MP4, у которого перед `ftyp` стоят байты, отличные от `00 00 00 18`, получат тип `application/octet-stream`.

## Примеры

**Пример.** Код определяет тип изображения, которое пришло из формы как data URI:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dataUri = 'data:application/octet-stream;base64,iVBORw0KGgoAAAAAAAAAAA==';

echo MimeType::getFromBase64($dataUri);
```

Данные начинаются с байтов PNG, поэтому код выведет `image/png`, хотя в префиксе указан другой тип.

## Смотрите также

- [MimeType::getByContent](get-by-content.md)
- [MimeType::isImage](is-image.md)
