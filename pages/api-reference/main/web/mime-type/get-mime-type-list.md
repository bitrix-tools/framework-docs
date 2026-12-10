---
title: Получить список MIME-типов MimeType::getMimeTypeList
description: Метод MimeType::getMimeTypeList возвращает встроенный список соответствий расширений файлов и MIME-типов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getMimeTypeList` возвращает встроенный список пар «расширение файла — MIME-тип». По этому списку работают методы [getByFileExtension](get-by-file-extension.md), [getByFilename](get-by-filename.md) и [getExtensionByMimeType](get-extension-by-mime-type.md).

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getMimeTypeList()
```

## Возвращаемое значение

Метод возвращает массив, в котором ключ — расширение файла без точки в нижнем регистре, значение — MIME-тип. Например, `'jpg' => 'image/jpeg'`, `'docx' => 'application/vnd.openxmlformats-officedocument.wordprocessingml.document'`.

## Особенности

Список задан в коде класса, изменить или дополнить его нельзя.

Одному MIME-типу соответствуют несколько расширений. Например, тип `image/jpeg` указан для `jpg`, `jpeg` и `jpe`, а тип `application/octet-stream` — для `bin`, `exe`, `so` и других.

## Примеры

**Пример.** Код собирает расширения файлов, которые в списке относятся к изображениям:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$imageExtensions = [];
foreach (MimeType::getMimeTypeList() as $extension => $mimeType)
{
    if (str_starts_with($mimeType, 'image/'))
    {
        $imageExtensions[] = $extension;
    }
}

echo implode(', ', $imageExtensions);
```

Код выведет расширения через запятую, среди них `jpg`, `png`, `gif`, `webp` и `svg`.

## Смотрите также

- [MimeType::getByFileExtension](get-by-file-extension.md)
- [MimeType::getExtensionByMimeType](get-extension-by-mime-type.md)
