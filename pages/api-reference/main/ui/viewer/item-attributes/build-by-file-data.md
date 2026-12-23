---
title: Создать атрибуты по массиву данных файла ItemAttributes::buildByFileData
description: Метод ItemAttributes::buildByFileData создает атрибуты просмотрщика по готовому массиву данных файла без запроса к таблице файлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ItemAttributes::buildByFileData` создает атрибуты просмотрщика по массиву данных файла. Класс не обращается к таблице файлов, поэтому метод подходит для списков, где данные всех файлов уже получили одним запросом.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public static function buildByFileData(array $fileData, $sourceUri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileData\* | `array` | Задает данные файла с ключами таблицы файлов, например результат `CFile::GetFileArray` |
| sourceUri\* | `string` или `Uri` | Задает адрес, по которому браузер получит файл. Попадает в атрибут `data-src` |

Тип `sourceUri` описывает назначение аргумента. Сигнатура PHP объявляет только тип `fileData`.

Метод читает ключи массива:

| Ключ | Описание |
| --- | --- |
| `ID` | ID файла. Обязательный ключ с непустым значением. Метод не проверяет, есть ли файл с таким ID |
| `CONTENT_TYPE` | MIME-тип, по которому класс выбирает тип просмотрщика. Без этого ключа PHP выдает предупреждение, а класс ищет тип только по имени файла |
| `ORIGINAL_NAME` | Имя файла. Класс берет из него расширение, если не нашел тип по `CONTENT_TYPE` |
| `FILE_SIZE` | Размер в байтах. Без него класс не ограничивает размер текстовых файлов |
| `WIDTH`, `HEIGHT` | Размеры изображения. Без них класс не добавляет атрибут `data-viewer-resized` |

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали, с атрибутами `data-viewer`, `data-viewer-type` и `data-src`. Изображение, которое помещается в 1920 × 1920 пикселей, получает еще и атрибут `data-viewer-resized`. По этому атрибуту просмотрщик загружает исходный файл, а не уменьшенную копию.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | В массиве нет ключа `ID` или его значение пустое, например `0` |
| `\TypeError` | Код передал в `fileData` не массив, например `false` из метода `CFile::GetFileArray`, когда файла нет |
| `\Bitrix\Main\SystemException` | Обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) модуля `main` вернул не массив либо массив с неподходящим классом |

## Примеры

**Пример.** Код создает атрибуты для изображения 800 × 600 пикселей:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'image/png',
    'ORIGINAL_NAME' => 'scheme.png',
    'WIDTH' => 800,
    'HEIGHT' => 600,
];

echo ItemAttributes::buildByFileData($file, '/local/show-file.php?fileId=15');
```

Код выведет:

```html
data-viewer="" data-viewer-type="image" data-src="/local/show-file.php?fileId=15" data-viewer-resized=""
```

## Смотрите также

- [ItemAttributes::tryBuildByFileData](try-build-by-file-data.md)
- [ItemAttributes::buildByFileId](build-by-file-id.md)
- [ItemAttributes::getViewerType](get-viewer-type.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
