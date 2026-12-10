---
title: Получить расширение файла по MIME-типу MimeType::getExtensionByMimeType
description: Метод MimeType::getExtensionByMimeType ищет MIME-тип во встроенном списке и возвращает первое подходящее расширение файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getExtensionByMimeType` возвращает расширение файла для MIME-типа. Метод ищет тип во встроенном списке, который возвращает [getMimeTypeList](get-mime-type-list.md).

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getExtensionByMimeType(string $mimeType): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mimeType\* | `string` | Задает MIME-тип, например `image/png` |

## Возвращаемое значение

Метод возвращает расширение без точки, например `png`. Если типа нет в списке, метод возвращает `null`.

## Особенности

Метод сравнивает строки точно, с учетом регистра. Тип `image/PNG` или тип с атрибутом `text/plain; charset=utf-8` метод не найдет. Чтобы отбросить атрибуты и привести регистр, сначала вызовите [normalize](normalize.md).

После `normalize` метод не найдет типы, которые в списке записаны со смешанным регистром, например `application/vnd.ms-powerpoint.presentation.macroEnabled.12` или `video/MP2T`. Типы, в которых встречается `excel` или `word`, `normalize` заменяет на `application/vnd.ms-excel` и `application/msword`.

Если типу соответствуют несколько расширений, метод возвращает первое по порядку в списке. Для `image/jpeg` это `jpg`, для `application/octet-stream` — `bin`.

Тип `application/zip` в списке отсутствует: для расширения `zip` указан `application/x-zip`. Для `application/zip` метод вернет `null`.

## Примеры

**Пример.** Код подбирает расширение для сохранения файла по типу из ответа сервера:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$contentType = 'image/png; charset=binary';

$extension = MimeType::getExtensionByMimeType(MimeType::normalize($contentType)) ?? 'bin';

echo 'file.' . $extension;
```

Код выведет `file.png`.

## Смотрите также

- [MimeType::getByFileExtension](get-by-file-extension.md)
- [MimeType::normalize](normalize.md)
